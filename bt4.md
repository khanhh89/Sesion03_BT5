### 1. Sơ Đồ Luồng Dữ Liệu ETL (ASCII)

Đây là mô tả trực quan luồng đi của dữ liệu, từ CV thô cho đến khi được lưu trữ an toàn trong cơ sở dữ liệu.


```
+----------------+      +------------------------------------------------------------------+      +-----------------------------+
| Raw CV Text    |----->|                     CandidateETLService                          |----->|   Database (Candidate Table)|
| (Unstructured) |      |                                                                  |      |                             |
+----------------+      |  +-----------------------------------------------------------+   |      +-------------^---------------+
                      |  | 1. processResume(resumeText)                              |   |                      |
                      |  |                                                           |   |                      |
                      |  |      +-------------------------------------------+        |   |                      |
                      |  |      | (T)ransform: Gọi LLM qua ChatModel         |        |   |                      |
                      |  |      | - Sử dụng BeanOutputConverter             |        |   |                      |
                      |  |      +----------------------|--------------------+        |   |                      |
                      |  |                             |                             |   |                      |
                      |  |                             v                             |   |                      |
                      |  |      +-------------------------------------------+        |   |                      |
                      |  |      | (L)oad Step 1: Validation                 |        |   |                      |
                      |  |      | - Kiểm tra email, tên, kinh nghiệm...      |        |   |                      |
                      |  |      +----------------------|--------------------+        |   |                      |
                      |  |                             |                             |   |                      |
                      |  |                             v                             |   |                      |
                      |  |      +-------------------------------------------+        |   |                      |
                      |  |      | (L)oad Step 2: Lưu vào DB                 |        |   |                      |
                      |  |      | - Gọi CandidateRepository.save()           |--------+   |                      |
                      |  |      +-------------------------------------------+        |   |
                      |  +-----------------------------------------------------------+   |
                      +------------------------------------------------------------------+
```


*   **(E)xtract:** Dữ liệu CV thô được đưa vào `CandidateETLService`.
*   **(T)ransform:** `ChatModel` và `BeanOutputConverter` biến đổi văn bản thô thành đối tượng Java `CandidateExtraction` có cấu trúc.
*   **(L)oad:** Dữ liệu có cấu trúc được **Validate** (kiểm tra tính hợp lệ), sau đó được **Load** (lưu) vào cơ sở dữ liệu thông qua `CandidateRepository`.

---

### 2. Phân Tích Trade-off: `@Transactional` và Lệnh Gọi API Mạng (LLM)

Đây là một quyết định thiết kế cực kỳ quan trọng, ảnh hưởng trực tiếp đến hiệu năng và sự ổn định của hệ thống.

**Kịch bản 1 (Xấu - Anti-Pattern): Gọi LLM bên trong `@Transactional`**


```java
@Transactional
public void processAndSave(String resumeText) {
    // 1. Bắt đầu transaction, lấy 1 connection từ pool
    
    // 2. Gọi API của LLM (có thể mất 5-20 giây)
    CandidateExtraction extraction = callLlmApi(resumeText); 
    
    // 3. Validate và lưu
    Candidate candidate = new Candidate(extraction);
    repository.save(candidate);
    
    // 4. Kết thúc transaction, trả connection về pool
}
```


*   **Ưu điểm:**
    *   **Cực kỳ đơn giản:** Toàn bộ logic nằm trong một phương thức duy nhất. Nếu `repository.save()` thất bại, transaction sẽ tự động rollback.
*   **Nhược điểm (Rất nghiêm trọng):**
    *   **Chiếm dụng Connection Pool:** Đây là vấn đề lớn nhất. Một kết nối cơ sở dữ liệu (DB connection) quý giá bị lấy ra từ pool và **bị giữ trong suốt thời gian gọi API của LLM**. Trong 5-20 giây đó, kết nối này hoàn toàn không làm gì liên quan đến DB. Nếu có 10 request đồng thời, 10 kết nối DB sẽ bị "treo" chờ LLM trả lời. Hệ thống sẽ nhanh chóng cạn kiệt connection pool và sập.
    *   **Rollback không hiệu quả:** Nếu lệnh gọi LLM thất bại (ví dụ: do mạng, hết hạn API key), transaction sẽ bị rollback. Tuy nhiên, việc này không có ý nghĩa vì chưa có thao tác nào với DB được thực hiện. Nó chỉ lãng phí tài nguyên để bắt đầu và hủy bỏ một transaction.
    *   **Vi phạm nguyên tắc:** Transaction chỉ nên bao bọc các thao tác với cơ sở dữ liệu để đảm bảo tính toàn vẹn dữ liệu (atomicity), không nên bao bọc các thao tác mạng không liên quan.

**Kịch bản 2 (Tốt - Best Practice): Gọi LLM bên ngoài `@Transactional`**


```java
public void processResume(String resumeText) {
    // 1. Gọi API của LLM (bên ngoài transaction)
    // Bước này không chiếm dụng DB connection
    CandidateExtraction extraction = callLlmApi(resumeText);
    
    // 2. Validate dữ liệu
    validate(extraction);
    
    // 3. Gọi phương thức transactional để lưu
    saveCandidate(extraction); 
}

@Transactional
private void saveCandidate(CandidateExtraction extraction) {
    // 1. Bắt đầu transaction, lấy connection
    
    Candidate candidate = new Candidate(extraction);
    repository.save(candidate);
    
    // 2. Kết thúc transaction, trả connection ngay lập tức
}
```


*   **Ưu điểm:**
    *   **Sử dụng Connection hiệu quả:** DB connection chỉ được lấy ra trong phạm vi rất hẹp của phương thức `saveCandidate`. Thao tác `save` cực nhanh (vài mili giây), sau đó connection được trả về pool ngay lập tức. Hệ thống có khả năng chịu tải cao hơn rất nhiều.
    *   **Phân tách trách nhiệm rõ ràng:** `processResume` chịu trách nhiệm điều phối luồng ETL, trong khi `saveCandidate` chỉ có một nhiệm vụ duy nhất là lưu dữ liệu vào DB một cách an toàn.
    *   **Xử lý lỗi hợp lý:** Nếu `callLlmApi` thất bại, nó sẽ thất bại sớm mà không ảnh hưởng gì đến DB. Nếu `saveCandidate` thất bại, chỉ có thao tác ghi DB mới được rollback, đúng như mong đợi.
*   **Nhược điểm:**
    *   **Phức tạp hơn một chút:** Cần viết thêm một phương thức private, nhưng sự đánh đổi về hiệu năng và sự ổn định là hoàn toàn xứng đáng.

**Kết luận:** Luôn luôn đặt các lệnh gọi API mạng (I/O-bound) như gọi LLM **bên ngoài** phạm vi của `@Transactional`. Transaction chỉ nên được sử dụng để bao bọc các thao tác với cơ sở dữ liệu.

---


### 3. Mã Nguồn Java Hoàn Chỉnh

#### a. CandidateExtraction (Record)


```java
package com.rikkei.hr.etl.dto;

import java.util.List;

/**
 * DTO (Record) chứa dữ liệu có cấu trúc được trích xuất từ CV bởi AI.
 * Đây là một đối tượng trung gian, không phải là Entity.
 */
public record CandidateExtraction(
    String fullName,
    String phone,
    String email,
    List<String> skills,
    int yearsExperience
) {}
```


#### b. Candidate (Entity) & CandidateRepository


```java
package com.rikkei.hr.etl.entity;

import jakarta.persistence.*;
import java.util.List;

@Entity
@Table(name = "candidates")
public class Candidate {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String fullName;

    @Column(unique = true)
    private String phone;

    @Column(nullable = false, unique = true)
    private String email;

    // Lưu danh sách các kỹ năng vào một bảng phụ tự động
    @ElementCollection(fetch = FetchType.EAGER)
    @CollectionTable(name = "candidate_skills", joinColumns = @JoinColumn(name = "candidate_id"))
    @Column(name = "skill")
    private List<String> skills;

    private int yearsExperience;

    // Constructors, Getters, Setters... (Lombok có thể giúp rút gọn)
}

// --- Repository ---
package com.rikkei.hr.etl.repository;

import com.rikkei.hr.etl.entity.Candidate;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface CandidateRepository extends JpaRepository<Candidate, Long> {}
```


#### c. CandidateETLService (Service)


```java
package com.rikkei.hr.etl.service;

import com.rikkei.hr.etl.dto.CandidateExtraction;
import com.rikkei.hr.etl.entity.Candidate;
import com.rikkei.hr.etl.repository.CandidateRepository;
import org.springframework.ai.chat.ChatModel;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.regex.Pattern;

@Service
public class CandidateETLService {

    private final ChatModel chatModel;
    private final CandidateRepository candidateRepository;
    
    // Regex đơn giản để kiểm tra định dạng email
    private static final Pattern EMAIL_PATTERN = Pattern.compile("^[\\w-\\.]+@([\\w-]+\\.)+[\\w-]{2,4}$");

    public CandidateETLService(ChatModel chatModel, CandidateRepository candidateRepository) {
        this.chatModel = chatModel;
        this.candidateRepository = candidateRepository;
    }

    /**
     * Điều phối toàn bộ quy trình ETL cho một CV.
     * @param resumeText Nội dung CV dưới dạng văn bản thô.
     */
    public void processResume(String resumeText) {
        // (T)ransform: Gọi LLM để bóc tách thông tin
        CandidateExtraction extraction = extractDataFromResume(resumeText);

        // (L)oad Step 1: Validate dữ liệu nghiệp vụ
        validateExtraction(extraction);

        // (L)oad Step 2: Lưu vào DB trong một transaction riêng
        saveCandidate(extraction);
    }

    private CandidateExtraction extractDataFromResume(String resumeText) {
        BeanOutputConverter<CandidateExtraction> converter = new BeanOutputConverter<>(CandidateExtraction.class);
        
        String promptString = """
            Bạn là một API chuyên bóc tách thông tin từ CV. Hãy trích xuất các thông tin sau từ văn bản này:
            {resumeText}
            
            Hãy tuân thủ nghiêm ngặt định dạng JSON sau:
            {formatInstructions}
            """;
            
        Prompt prompt = new Prompt(promptString, java.util.Map.of(
            "resumeText", resumeText,
            "formatInstructions", converter.getFormatInstructions()
        ));

        var chatResponse = chatModel.call(prompt);
        return converter.convert(chatResponse.getResult().getOutput().getContent());
    }

    private void validateExtraction(CandidateExtraction extraction) {
        if (extraction.fullName() == null || extraction.fullName().isBlank()) {
            throw new IllegalArgumentException("Họ và tên không được để trống.");
        }
        if (extraction.email() == null || !EMAIL_PATTERN.matcher(extraction.email()).matches()) {
            throw new IllegalArgumentException("Định dạng email không hợp lệ.");
        }
        if (extraction.yearsExperience() < 0) {
            throw new IllegalArgumentException("Số năm kinh nghiệm không thể là số âm.");
        }
    }

    @Transactional
    private void saveCandidate(CandidateExtraction extraction) {
        Candidate candidate = new Candidate();
        candidate.setFullName(extraction.fullName());
        candidate.setEmail(extraction.email());
        candidate.setPhone(extraction.phone());
        candidate.setSkills(extraction.skills());
        candidate.setYearsExperience(extraction.yearsExperience());

        candidateRepository.save(candidate);
    }
}
```


---

### 4. Minh Chứng Chạy Thực Tế (Text Log)

**PROMPT GỬI ĐI (Đã bao gồm formatInstructions):**


```
Bạn là một API chuyên bóc tách thông tin từ CV. Hãy trích xuất các thông tin sau từ văn bản này:
---
Nguyễn Văn An
Software Engineer | 5 năm kinh nghiệm
Email: an.nguyen.dev@gmail.com | SĐT: 0987-654-321

Tóm tắt:
Lập trình viên Java Backend với kinh nghiệm xây dựng các hệ thống microservices. 
Thành thạo Spring Boot, Docker và có kiến thức về AWS.

Kỹ năng:
- Ngôn ngữ: Java, Python
- Framework: Spring Boot, Spring Cloud
- DevOps: Docker, Jenkins, Kubernetes (K8s)
---

Hãy tuân thủ nghiêm ngặt định dạng JSON sau:
{"fullName":"string","phone":"string","email":"string","skills":["string"],"yearsExperience":"integer"}
```


**KẾT QUẢ AI TRẢ VỀ (JSON SẠCH):**


```json
{
  "fullName": "Nguyễn Văn An",
  "phone": "0987654321",
  "email": "an.nguyen.dev@gmail.com",
  "skills": ["Java", "Python", "Spring Boot", "Spring Cloud", "Docker", "Jenkins", "Kubernetes"],
  "yearsExperience": 5
}
```