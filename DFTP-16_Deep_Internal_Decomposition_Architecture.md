# DFTP-16 — Complete Architecture & Deep Internal Computational Decomposition

> **Framework:** Multi-Source Correlation & Indirect Data Flow Reconstruction  
> **Architecture Paradigm:** Core Architecture · Recursive Decomposition · Matrix-Based Computation  
> **Document Version:** 1.0  
> **Date:** 2026-12-04  

---

## Mục Lục

1. [Tổng Quan & Nguyên Tắc Thiết Kế](#1-tổng-quan--nguyên-tắc-thiết-kế)
2. [Cấu Trúc Phân Rã Chuẩn 7 Tầng (D1–D7)](#2-cấu-trúc-phân-rã-chuẩn-7-tầng-d1d7)
3. [Phân Rã Lõi Của 12 Phân Hệ (16.1 – 16.12)](#3-phân-rã-lõi-của-12-phân-hệ-161--1612)
   - [16.1 — Evidence Source Identification](#161--evidence-source-identification)
   - [16.2 — Cross-Source Correlation](#162--cross-source-correlation)
   - [16.3 — Forward Data Flow Tracing](#163--forward-data-flow-tracing)
   - [16.4 — Backward Data Flow Tracing](#164--backward-data-flow-tracing)
   - [16.5 — Undeclared Flow Detection](#165--undeclared-flow-detection)
   - [16.6 — Dependency Reconstruction](#166--dependency-reconstruction)
   - [16.7 — Temporal Correlation](#167--temporal-correlation)
   - [16.8 — Entity Resolution](#168--entity-resolution)
   - [16.9 — Contradiction Detection](#169--contradiction-detection)
   - [16.10 — Evidence Graph Construction](#1610--evidence-graph-construction)
   - [16.11 — Confidence & Uncertainty Assessment](#1611--confidence--uncertainty-assessment)
   - [16.12 — Coverage & Unknown Gap Analysis](#1612--coverage--unknown-gap-analysis)
4. [Internal Convergence — Cơ Chế Hội Tụ Bên Trong](#4-internal-convergence--cơ-chế-hội-tụ-bên-trong)
   - [4.1 Unified Evidence Representation](#41-unified-evidence-representation)
   - [4.2 Multi-Matrix Computational Core](#42-multi-matrix-computational-core)
   - [4.3 Recursive Computational Convergence](#43-recursive-computational-convergence)
   - [4.4 Đệ Quy Đến Primitive Operations (Minh Họa Chi Tiết)](#44-đệ-quy-đến-primitive-operations-minh-họa-chi-tiết)
5. [Computational Primitive Registry](#5-computational-primitive-registry)
6. [Điều Kiện Hoàn Tất Phân Rã & Lộ Trình Triển Khai](#6-điều-kiện-hoàn-tất-phân-rã--lộ-trình-triển-khai)

---

## 1. Tổng Quan & Nguyên Tắc Thiết Kế

Phần trước mới là **Outer Architecture**: chia DFTP-16 thành 12 phân hệ và xác định quan hệ giữa chúng, chưa đi vào cấu trúc thuật toán bên trong từng nút. Để đạt năng lực thực thi và kiểm chứng tính toán, kiến trúc chuyển sang mô hình **Recursive Core Decomposition & Computational Convergence**.

### Nguyên tắc thiết kế cốt lõi

1. **Không phân nhánh hình thức:** Không phân nhánh từ tên của phân hệ bên ngoài.
2. **Truy thẳng cơ chế nội tại:** Đi thẳng vào toàn bộ cơ chế tính toán bên trong từng phân hệ.
3. **Phân rã đa lớp:** Mỗi cơ chế tiếp tục phân rã thành các thuật toán, phép toán, điều kiện và trạng thái trung gian.
4. **Điểm dừng nguyên tử:** Tiếp tục phân rã đến khi gặp các phép tính nguyên tử hoặc *primitive operation*.
5. **Hội tụ kiểm chứng:** Các nhánh phải hội tụ trở lại thành kết quả tính toán có thể kiểm chứng.

> **Bản chất kiến trúc:** DFTP-16 không phải một cái cây có 12 nhánh lớn, mà là **12 vùng tính toán**, mỗi vùng sở hữu một mạng lưới phân rã lõi cực sâu và liên thông qua không gian biểu diễn chung.

---

## 2. Cấu Trúc Phân Rã Chuẩn 7 Tầng (D1–D7)

Mỗi phân hệ được phân rã theo 7 tầng nội tại:

| Tầng | Nội dung | Câu hỏi tính toán |
| :--- | :--- | :--- |
| **D1** | Data Representation | Dữ liệu được biểu diễn thế nào? |
| **D2** | Primitive Operations | Những phép toán cơ bản nào được thực hiện? |
| **D3** | Algorithmic Mechanisms | Thuật toán nào xử lý dữ liệu? |
| **D4** | Intermediate Computation | Trạng thái trung gian được tính ra sao? |
| **D5** | Constraint & Validation | Điều kiện nào xác nhận hoặc loại bỏ kết quả? |
| **D6** | Convergence | Các nhánh tính toán hội tụ như thế nào? |
| **D7** | Output Reconstruction | Kết quả được tái dựng thành cấu trúc nào? |

*Ghi chú:* Đây là chiều sâu phân rã thiết kế, không phải giới hạn độ sâu. Một thuật toán ở **D3** vẫn có thể tiếp tục được phân rã đến từng phép toán cơ bản ở **D2**.

---

## 3. Phân Rã Lõi Của 12 Phân Hệ (16.1 – 16.12)

### 16.1 — Evidence Source Identification

**Bài toán lõi:** Xác định, phân loại và trích xuất cấu trúc bằng chứng từ các nguồn không đồng nhất.

```text
16.1 Evidence Source Identification
│
├── 16.1.1 Source Discovery
│   ├── Source Enumeration
│   │   ├── File System Enumeration
│   │   ├── Database Catalog Enumeration
│   │   ├── API Endpoint Discovery
│   │   ├── Log Stream Discovery
│   │   └── Metadata Repository Discovery
│   │
│   ├── Source Fingerprinting
│   │   ├── File Signature Detection
│   │   ├── Format Identification
│   │   ├── Schema Fingerprinting
│   │   └── Structural Signature Extraction
│   │
│   └── Source Classification
│       ├── Structured Data
│       ├── Semi-Structured Data
│       ├── Unstructured Data
│       └── Event / Execution Data
│
├── 16.1.2 Metadata Extraction
│   ├── Schema Extraction
│   ├── Field Extraction
│   ├── Type Inference
│   ├── Timestamp Extraction
│   ├── Identifier Extraction
│   └── Provenance Extraction
│
├── 16.1.3 Structural Normalization
│   ├── Field Mapping
│   ├── Type Canonicalization
│   ├── Timestamp Standardization
│   ├── Identifier Normalization
│   └── Missing-Value Encoding
│
├── 16.1.4 Source Quality Assessment
│   ├── Completeness Measurement
│   ├── Validity Checking
│   ├── Consistency Checking
│   ├── Freshness Assessment
│   └── Duplication Detection
│
└── 16.1.5 Source Evidence Encoding
    ├── Source Vector Construction
    ├── Metadata Matrix Construction
    ├── Schema Mapping Matrix
    └── Provenance Record Generation
```

**Các phép tính lõi:**
- **Schema similarity:** So sánh cấu trúc schema giữa các nguồn.
- **Type compatibility:** Xác định khả năng tương thích kiểu dữ liệu.
- **Missingness:** Tính tỷ lệ giá trị thiếu.
- **Duplicate ratio:** Đo tỷ lệ bản ghi trùng.
- **Freshness:** Tính độ mới của bằng chứng theo thời gian.

**Hội tụ thành:**

$$S_i = (ID_i,\ Schema_i,\ Metadata_i,\ Quality_i,\ Provenance_i)$$

---

### 16.2 — Cross-Source Correlation

**Bài toán lõi:** Tìm quan hệ giữa các bản ghi thuộc những nguồn khác nhau, ngay cả khi chúng không có chung khóa định danh.

```text
16.2 Cross-Source Correlation
│
├── 16.2.1 Feature Extraction
│   ├── Identifier Features
│   ├── Attribute Features
│   ├── Structural Features
│   ├── Behavioral Features
│   └── Contextual Features
│
├── 16.2.2 Feature Transformation
│   ├── Categorical Encoding
│   ├── Numerical Scaling
│   ├── String Normalization
│   ├── Tokenization
│   └── Feature Weighting
│
├── 16.2.3 Candidate Pair Generation
│   ├── Blocking
│   ├── Sorted Neighborhood
│   ├── Inverted Index Retrieval
│   ├── Locality-Sensitive Hashing
│   └── Candidate Pruning
│
├── 16.2.4 Pairwise Similarity Computation
│   ├── Exact Matching
│   ├── Edit Distance
│   ├── Jaro-Winkler Similarity
│   ├── Cosine Similarity
│   ├── Jaccard Similarity
│   └── Numeric Distance
│
├── 16.2.5 Correlation Scoring
│   ├── Weighted Similarity
│   ├── Probabilistic Record Linkage
│   ├── Fellegi-Sunter Model
│   └── Threshold Calibration
│
├── 16.2.6 Match Decision
│   ├── Match
│   ├── Non-Match
│   ├── Possible Match
│   └── Ambiguous Match
│
└── 16.2.7 Correlation Validation
    ├── False Positive Analysis
    ├── False Negative Analysis
    ├── Pair Consistency
    └── Cross-Source Verification
```

**Các thuật toán trọng tâm:**
- **Blocking:** Giảm số cặp cần so sánh.
- **Edit Distance:** Tính khoảng cách chỉnh sửa chuỗi.
- **Cosine Similarity:** Đo tương đồng vector.
- **Fellegi-Sunter:** Suy luận xác suất hai bản ghi cùng thực thể.
- **Threshold Optimization:** Tìm ngưỡng phân loại phù hợp.

---

### 16.3 — Forward Data Flow Tracing

**Bài toán lõi:** Từ một điểm dữ liệu ban đầu, tính toán tất cả những đường đi có thể dẫn tới các trạng thái hoặc đích tiếp theo.

```text
16.3 Forward Data Flow Tracing
│
├── 16.3.1 Initial State Identification
│   ├── Source Node Selection
│   ├── Initial Data State
│   └── Initial Execution Context
│
├── 16.3.2 Successor Discovery
│   ├── Direct Successor Extraction
│   ├── Indirect Successor Inference
│   ├── API Call Resolution
│   ├── Job / Pipeline Resolution
│   └── Event Consumer Resolution
│
├── 16.3.3 State Transition Computation
│   ├── State Representation
│   ├── Transition Function
│   ├── Data Transformation Mapping
│   ├── State Propagation
│   └── Transition Validation
│
├── 16.3.4 Graph Traversal
│   ├── Breadth-First Search
│   ├── Depth-First Search
│   ├── Topological Traversal
│   ├── Reachability Computation
│   └── Cycle Detection
│
├── 16.3.5 Path Reconstruction
│   ├── Path Enumeration
│   ├── Path Deduplication
│   ├── Path Constraint Checking
│   ├── Path Ranking
│   └── Path Provenance
│
└── 16.3.6 Forward Closure
    ├── Reachable Node Set
    ├── Reachable Edge Set
    ├── Terminal Node Detection
    └── Unresolved Successor Detection
```

**Trọng tâm toán học:**

$$R_{k+1} = R_k \cup N^+(R_k)$$

Trong đó:
- $R_k$: Tập node đã xác định ở vòng lặp $k$.
- $N^+(R_k)$: Các node kế tiếp.
- $R_{k+1}$: Tập node sau khi mở rộng.

**Điều kiện dừng (Fixed Point):**

$$R_{k+1} = R_k$$

Đây là phép tính *reachability* đến điểm bất động (fixed point).

---

### 16.4 — Backward Data Flow Tracing

**Bài toán lõi:** Từ một đích dữ liệu hoặc trạng thái quan sát được, tái dựng những nguồn và biến đổi có thể đã tạo ra nó.

```text
16.4 Backward Data Flow Tracing
│
├── 16.4.1 Target State Identification
│   ├── Target Node
│   ├── Target Attribute
│   ├── Target Value
│   └── Target Timestamp
│
├── 16.4.2 Predecessor Discovery
│   ├── Direct Predecessor Extraction
│   ├── Reverse Dependency Lookup
│   ├── Parent Event Resolution
│   ├── Upstream Job Resolution
│   └── Source Candidate Retrieval
│
├── 16.4.3 Reverse Transformation Analysis
│   ├── Transformation Identification
│   ├── Input-Output Mapping
│   ├── Reversible Transformation Analysis
│   ├── Non-Reversible Transformation Analysis
│   └── Information Loss Assessment
│
├── 16.4.4 Backward Traversal
│   ├── Reverse BFS
│   ├── Reverse DFS
│   ├── Reverse Reachability
│   └── Ancestor Enumeration
│
├── 16.4.5 Origin Reconstruction
│   ├── Candidate Source Identification
│   ├── Source Path Reconstruction
│   ├── Origin Ranking
│   └── Alternative Origin Preservation
│
└── 16.4.6 Backward Closure
    ├── Ancestor Set
    ├── Root Candidate Set
    ├── Unresolved Predecessors
    └── Origin Completeness
```

**Lưu ý nghịch đảo toán học:** Không phải mọi phép biến đổi đều có phép nghịch đảo. Ví dụ:

$$y = x_1 + x_2$$

Biết $y$ không đủ để xác định duy nhất $x_1, x_2$. Vì vậy, backward tracing cần phân biệt rõ 4 mức tái dựng:
- **Exact reconstruction** (Tái dựng chính xác)
- **Constraint-based reconstruction** (Tái dựng dựa trên ràng buộc)
- **Probabilistic reconstruction** (Tái dựng xác suất)
- **Non-identifiable origin** (Nguồn gốc không thể định danh duy nhất)

---

### 16.5 — Undeclared Flow Detection

**Bài toán lõi:** Phát hiện luồng dữ liệu thực tế hoặc có bằng chứng tồn tại nhưng không xuất hiện trong mô hình luồng được khai báo.

```text
16.5 Undeclared Flow Detection
│
├── 16.5.1 Declared Flow Extraction
│   ├── Configuration Parsing
│   ├── Architecture Flow Extraction
│   ├── API Contract Extraction
│   └── Policy Flow Extraction
│
├── 16.5.2 Observed Flow Extraction
│   ├── Network Event Extraction
│   ├── Application Log Extraction
│   ├── Database Access Extraction
│   ├── Message Queue Extraction
│   └── Execution Trace Extraction
│
├── 16.5.3 Flow Normalization
│   ├── Endpoint Normalization
│   ├── Identity Mapping
│   ├── Direction Normalization
│   └── Temporal Alignment
│
├── 16.5.4 Flow Set Comparison
│   ├── Set Difference
│   ├── Graph Difference
│   ├── Structural Deviation
│   └── Semantic Deviation
│
├── 16.5.5 Anomaly Detection
│   ├── Rule-Based Detection
│   ├── Statistical Anomaly Detection
│   ├── Isolation Forest
│   ├── Density-Based Detection
│   └── Sequence Anomaly Detection
│
└── 16.5.6 Undeclared Flow Classification
    ├── Confirmed Undeclared
    ├── Potential Undeclared
    ├── Incomplete Declaration
    ├── Observation Artifact
    └── Unresolved Flow
```

**Phép tính lõi:**

$$F_{\text{undeclared}} = F_{\text{observed}} \setminus F_{\text{declared}}$$

*Điều kiện bắt buộc:* Phải kiểm tra tính tương thích về thời gian, danh tính, phạm vi và ngữ nghĩa trước khi kết luận một luồng là không khai báo.

---

### 16.6 — Dependency Reconstruction

**Bài toán lõi:** Tái dựng toàn bộ quan hệ phụ thuộc trực tiếp, gián tiếp và phụ thuộc điều kiện giữa các thành phần.

```text
16.6 Dependency Reconstruction
│
├── 16.6.1 Dependency Extraction
│   ├── Static Dependency Extraction
│   ├── Runtime Dependency Extraction
│   ├── Data Dependency Extraction
│   ├── Control Dependency Extraction
│   └── Temporal Dependency Extraction
│
├── 16.6.2 Dependency Classification
│   ├── Direct Dependency
│   ├── Transitive Dependency
│   ├── Conditional Dependency
│   ├── Optional Dependency
│   └── Cyclic Dependency
│
├── 16.6.3 Dependency Inference
│   ├── Program Slicing
│   ├── Data Lineage Inference
│   ├── Control Flow Analysis
│   ├── Static Analysis
│   └── Dynamic Analysis
│
├── 16.6.4 Dependency Closure
│   ├── Transitive Closure
│   ├── Reachability
│   ├── Strongly Connected Components
│   └── Dependency Chain Expansion
│
├── 16.6.5 Dependency Validation
│   ├── Circularity Checking
│   ├── Broken Dependency Detection
│   ├── Orphan Detection
│   └── Constraint Validation
│
└── 16.6.6 Dependency Graph Reconstruction
    ├── Node Construction
    ├── Edge Construction
    ├── Edge Classification
    └── Graph Consistency
```

**Phân tách bản chất quan hệ:** Dependency không đồng nghĩa với data flow. Ba loại phụ thuộc dưới đây phải có biểu diễn tách biệt:
- **Data dependency:** Thành phần $B$ sử dụng dữ liệu do $A$ tạo ra.
- **Control dependency:** Việc thực thi $B$ phụ thuộc điều kiện tại $A$.
- **Temporal dependency:** $B$ chỉ xảy ra sau một sự kiện hoặc trạng thái của $A$.

---

### 16.7 — Temporal Correlation

**Bài toán lõi:** Tìm và xác minh quan hệ giữa các sự kiện thông qua thời gian, thứ tự, khoảng cách và quan hệ đồng thời.

```text
16.7 Temporal Correlation
│
├── 16.7.1 Timestamp Extraction
│   ├── Event Timestamp
│   ├── Processing Timestamp
│   ├── Ingestion Timestamp
│   ├── Source Clock Identification
│   └── Timestamp Precision
│
├── 16.7.2 Temporal Normalization
│   ├── Timezone Conversion
│   ├── Clock Offset Estimation
│   ├── Clock Drift Estimation
│   ├── Precision Alignment
│   └── Event-Time Reconstruction
│
├── 16.7.3 Temporal Relationship Computation
│   ├── Before / After
│   ├── During / Contains
│   ├── Overlaps
│   ├── Starts / Finishes
│   ├── Meets
│   └── Concurrent Events
│
├── 16.7.4 Temporal Window Computation
│   ├── Sliding Window
│   ├── Tumbling Window
│   ├── Session Window
│   ├── Window Join
│   └── Event-Time Window
│
├── 16.7.5 Event Sequence Reconstruction
│   ├── Sequence Alignment
│   ├── Partial Order Reconstruction
│   ├── Event Ordering
│   ├── Missing Event Detection
│   └── Out-of-Order Event Handling
│
├── 16.7.6 Temporal Correlation Scoring
│   ├── Time Distance
│   ├── Sequence Similarity
│   ├── Temporal Constraint Satisfaction
│   └── Conditional Probability
│
└── 16.7.7 Temporal Validation
    ├── Impossible Ordering Detection
    ├── Clock Inconsistency Detection
    ├── Duplicate Event Detection
    └── Temporal Uncertainty
```

**Các kỹ thuật toán học cần có:**

1. **Time Difference:**
   $$\Delta t_{ij} = t_j - t_i$$

2. **Temporal Window:**
   $$W_i = [t_i - \delta_1,\ t_i + \delta_2]$$

3. **Partial Order:** Không phải mọi sự kiện đều có thể sắp xếp thành một chuỗi tuyến tính. Các sự kiện độc lập có thể đồng thời hoặc không xác định được thứ tự. Do đó, hệ thống bắt buộc dùng mô hình **Partial Order** thay vì chỉ sắp xếp (sort) timestamp đơn thuần.

---

### 16.8 — Entity Resolution

**Bài toán lõi:** Xác định những bản ghi khác nhau có cùng đại diện cho một thực thể hay không, đồng thời duy trì các trường hợp chưa đủ bằng chứng.

```text
16.8 Entity Resolution
│
├── 16.8.1 Entity Attribute Extraction
│   ├── Identifier Extraction
│   ├── Name Extraction
│   ├── Address Extraction
│   ├── Temporal Attribute Extraction
│   └── Context Attribute Extraction
│
├── 16.8.2 Attribute Normalization
│   ├── String Canonicalization
│   ├── Unicode Normalization
│   ├── Abbreviation Resolution
│   ├── Token Normalization
│   └── Attribute Standardization
│
├── 16.8.3 Candidate Generation
│   ├── Exact Blocking
│   ├── Phonetic Blocking
│   ├── Sorted Neighborhood
│   ├── Inverted Index
│   └── Approximate Nearest Neighbors
│
├── 16.8.4 Pairwise Matching
│   ├── Exact Attribute Matching
│   ├── Fuzzy String Matching
│   ├── Semantic Similarity
│   ├── Contextual Similarity
│   └── Temporal Compatibility
│
├── 16.8.5 Entity Decision
│   ├── Deterministic Matching
│   ├── Probabilistic Matching
│   ├── Threshold Classification
│   └── Ambiguity Detection
│
├── 16.8.6 Entity Clustering
│   ├── Connected Components
│   ├── Hierarchical Clustering
│   ├── Correlation Clustering
│   ├── Cluster Consistency
│   └── Cluster Splitting
│
└── 16.8.7 Identity Consolidation
    ├── Canonical Entity ID
    ├── Alias Mapping
    ├── Attribute Reconciliation
    ├── Identity Provenance
    └── Entity Versioning
```

**Phép tính tương đồng tổng hợp:**

$$M_{ij} = \sum_{k=1}^{p} w_k s_k(x_i, x_j)$$

Trong đó:
- $x_i, x_j$: Hai bản ghi cần đối chiếu.
- $s_k$: Độ tương đồng của thuộc tính thứ $k$.
- $w_k$: Trọng số thuộc tính.
- $M_{ij}$: Điểm tương đồng tổng hợp.

*Nguyên tắc:* Không được dùng điểm tương đồng đơn thuần để khẳng định hai thực thể là một.

---

### 16.9 — Contradiction Detection

**Bài toán lõi:** Phát hiện những bằng chứng không thể đồng thời đúng theo cùng một giả định, phạm vi và thời điểm.

```text
16.9 Contradiction Detection
│
├── 16.9.1 Evidence Claim Extraction
│   ├── Claim Identification
│   ├── Subject Extraction
│   ├── Predicate Extraction
│   ├── Object Extraction
│   └── Context Extraction
│
├── 16.9.2 Claim Normalization
│   ├── Semantic Normalization
│   ├── Entity Alignment
│   ├── Temporal Alignment
│   └── Scope Alignment
│
├── 16.9.3 Contradiction Candidate Generation
│   ├── Same Subject Detection
│   ├── Same Predicate Detection
│   ├── Opposite Value Detection
│   ├── Mutually Exclusive State Detection
│   └── Constraint Conflict Detection
│
├── 16.9.4 Logical Consistency Analysis
│   ├── Boolean Constraint Checking
│   ├── Predicate Logic
│   ├── SAT Solving
│   ├── SMT Solving
│   └── Temporal Logic Checking
│
├── 16.9.5 Numerical Contradiction Analysis
│   ├── Interval Overlap Analysis
│   ├── Range Violation
│   ├── Conservation Constraint
│   └── Statistical Inconsistency
│
├── 16.9.6 Conflict Classification
│   ├── Direct Contradiction
│   ├── Temporal Contradiction
│   ├── Structural Contradiction
│   ├── Numerical Contradiction
│   └── Apparent Contradiction
│
└── 16.9.7 Conflict Resolution
    ├── Source Reliability Comparison
    ├── Provenance Comparison
    ├── Temporal Version Comparison
    ├── Alternative Hypothesis Generation
    └── Unresolved Conflict Preservation
```

**Điều kiện tiền đề của mâu thuẫn:**

$$A \neq B$$

không tự động có nghĩa là $A$ mâu thuẫn với $B$. Ví dụ, hai nguồn ghi hai địa chỉ khác nhau nhưng ở hai thời điểm khác nhau có thể hoàn toàn nhất quán. Phép kiểm tra mâu thuẫn chỉ hợp lệ khi thỏa mãn điều kiện tiền đề:

$$\text{SameEntity} \land \text{SameScope} \land \text{CompatibleTime}$$

trước khi tiến hành kiểm tra tính tương thích logic.

---

### 16.10 — Evidence Graph Construction

**Bài toán lõi:** Chuyển toàn bộ bằng chứng, quan hệ, giả thuyết và độ tin cậy thành một cấu trúc đồ thị có thể truy vấn, cập nhật và kiểm chứng.

```text
16.10 Evidence Graph Construction
│
├── 16.10.1 Graph Element Extraction
│   ├── Entity Node Extraction
│   ├── Source Node Extraction
│   ├── Event Node Extraction
│   ├── Transformation Node Extraction
│   └── Claim Node Extraction
│
├── 16.10.2 Edge Extraction
│   ├── Data Flow Edge
│   ├── Dependency Edge
│   ├── Temporal Edge
│   ├── Identity Edge
│   ├── Evidence Support Edge
│   └── Contradiction Edge
│
├── 16.10.3 Graph Schema Construction
│   ├── Node Type Definition
│   ├── Edge Type Definition
│   ├── Property Definition
│   ├── Cardinality Constraints
│   └── Graph Ontology
│
├── 16.10.4 Graph Assembly
│   ├── Node Creation
│   ├── Edge Creation
│   ├── Node Deduplication
│   ├── Edge Deduplication
│   └── Provenance Attachment
│
├── 16.10.5 Graph Structural Computation
│   ├── Adjacency Matrix
│   ├── Incidence Matrix
│   ├── Degree Computation
│   ├── Reachability Matrix
│   ├── Connected Components
│   └── Strongly Connected Components
│
├── 16.10.6 Graph Integrity Validation
│   ├── Referential Integrity
│   ├── Orphan Node Detection
│   ├── Invalid Edge Detection
│   ├── Cycle Validation
│   └── Schema Validation
│
└── 16.10.7 Graph Query & Reconstruction
    ├── Path Query
    ├── Subgraph Extraction
    ├── Neighborhood Expansion
    ├── Pattern Matching
    └── Graph Versioning
```

**Ma trận lõi của đồ thị:**

Với đồ thị $G = (V, E)$:
- **Ma trận kề (Adjacency Matrix):**
  $$A \in \{0, 1\}^{|V| \times |V|}$$
- **Ma trận liên thuộc (Incidence Matrix):**
  $$B \in \{-1, 0, 1\}^{|V| \times |E|}$$

Với đồ thị có hướng, quy ước chuẩn:
- $-1$: Node nguồn của cạnh.
- $+1$: Node đích của cạnh.
- $0$: Không liên quan.

*Yêu cầu toàn vẹn:* Một đồ thị bằng chứng tốt phải lưu cả quan hệ và nguồn chứng minh (*provenance*) cho quan hệ đó. Không được biến một suy luận thành một sự kiện đã xác minh.

---

### 16.11 — Confidence & Uncertainty Assessment

**Bài toán lõi:** Định lượng mức độ được hỗ trợ của từng kết luận và biểu diễn những gì chưa thể xác định.

```text
16.11 Confidence & Uncertainty Assessment
│
├── 16.11.1 Evidence Reliability Modeling
│   ├── Source Reliability
│   ├── Evidence Integrity
│   ├── Evidence Freshness
│   ├── Observation Quality
│   └── Provenance Completeness
│
├── 16.11.2 Uncertainty Decomposition
│   ├── Aleatoric Uncertainty
│   ├── Epistemic Uncertainty
│   ├── Measurement Uncertainty
│   ├── Model Uncertainty
│   └── Missing Evidence Uncertainty
│
├── 16.11.3 Probabilistic Computation
│   ├── Prior Probability
│   ├── Likelihood Estimation
│   ├── Posterior Probability
│   ├── Bayesian Updating
│   └── Conditional Independence Analysis
│
├── 16.11.4 Evidence Aggregation
│   ├── Independent Evidence Combination
│   ├── Correlated Evidence Adjustment
│   ├── Likelihood Ratio
│   ├── Bayesian Network Inference
│   └── Evidence Conflict Handling
│
├── 16.11.5 Confidence Calibration
│   ├── Calibration Curve
│   ├── Brier Score
│   ├── Expected Calibration Error
│   └── Threshold Validation
│
├── 16.11.6 Sensitivity Analysis
│   ├── Parameter Perturbation
│   ├── Weight Sensitivity
│   ├── Scenario Analysis
│   └── Robustness Testing
│
└── 16.11.7 Uncertainty Reporting
    ├── Confidence Interval
    ├── Credible Interval
    ├── Posterior Distribution
    ├── Unresolved Hypothesis
    └── Evidence Limitation
```

**Phép tính Bayes:**

$$P(H \mid E) = \frac{P(E \mid H)P(H)}{P(E)}$$

Trong đó:
- $H$: Giả thuyết về một luồng dữ liệu.
- $E$: Bằng chứng quan sát được.
- $P(H)$: Xác suất tiên nghiệm.
- $P(H \mid E)$: Xác suất hậu nghiệm.

*Lưu ý quan trọng về tính độc lập:* Nếu 5 log cùng được sinh ra từ một hệ thống, chúng không mặc nhiên là 5 bằng chứng độc lập. Cần mô hình hóa sự phụ thuộc để tránh tăng *confidence* giả tạo.

---

### 16.12 — Coverage & Unknown Gap Analysis

**Bài toán lõi:** Xác định phần nào của hệ thống đã được tái dựng, phần nào còn thiếu, phần nào không quan sát được và phần nào chưa thể kết luận.

```text
16.12 Coverage & Unknown Gap Analysis
│
├── 16.12.1 Reconstruction Universe Definition
│   ├── Expected Entity Universe
│   ├── Expected Source Universe
│   ├── Expected Flow Universe
│   ├── Expected Dependency Universe
│   └── Scope Boundary Definition
│
├── 16.12.2 Coverage Computation
│   ├── Source Coverage
│   ├── Entity Coverage
│   ├── Flow Coverage
│   ├── Dependency Coverage
│   ├── Temporal Coverage
│   └── Evidence Coverage
│
├── 16.12.3 Missing Element Detection
│   ├── Missing Source Detection
│   ├── Missing Node Detection
│   ├── Missing Edge Detection
│   ├── Missing Event Detection
│   └── Missing Attribute Detection
│
├── 16.12.4 Unknown Gap Classification
│   ├── Known Missing
│   ├── Unknown Missing
│   ├── Unobservable Region
│   ├── Unresolved Relationship
│   ├── Ambiguous Identity
│   └── Unverified Hypothesis
│
├── 16.12.5 Gap Impact Analysis
│   ├── Dependency Impact
│   ├── Path Disruption Impact
│   ├── Critical Node Impact
│   ├── Conclusion Sensitivity
│   └── Uncertainty Propagation
│
├── 16.12.6 Investigation Prioritization
│   ├── Information Gain
│   ├── Expected Uncertainty Reduction
│   ├── Dependency Centrality
│   ├── Investigation Cost
│   └── Expected Value of Information
│
└── 16.12.7 Coverage Closure
    ├── Gap Resolution
    ├── Evidence Recollection
    ├── Graph Reconstruction Update
    ├── Coverage Recalculation
    └── Residual Unknown Registry
```

**Công thức đo độ phủ:**

$$\text{Coverage} = \frac{\text{Verified Elements}}{\text{Expected Elements}}$$

*Giới hạn mẫu số:* Mẫu số chỉ hợp lệ khi tập $\text{Expected Elements}$ được xác định có căn cứ. Khi không biết tổng số luồng thực tế, hệ thống không được phép tuyên bố đã bao phủ 100%.

---

## 4. Internal Convergence — Cơ Chế Hội Tụ Bên Trong

Đây là lớp liên kết 12 phân hệ lõi thành một hệ thống tính toán thống nhất. Thay vì chỉ nối tuần tự output của phân hệ A sang input của B, toàn bộ kiến trúc vận hành trên một **lớp biểu diễn tính toán chung** (*Unified Computational Representation*).

### 4.1 Unified Evidence Representation

Mỗi bằng chứng được biểu diễn bằng một vector chuẩn hóa:

$$e_i = [s_i,\ x_i,\ t_i,\ o_i,\ d_i,\ p_i,\ q_i]$$

| Biến | Ý nghĩa |
| :--- | :--- |
| $s_i$ | Source identity |
| $x_i$ | Entity identity |
| $t_i$ | Timestamp |
| $o_i$ | Operation / event |
| $d_i$ | Data state |
| $p_i$ | Provenance |
| $q_i$ | Quality / uncertainty |

Tập bằng chứng toàn hệ thống:

$$\mathcal{E} = \{e_1, e_2, \ldots, e_n\}$$

Từ đây, toàn bộ 12 phân hệ cùng thao tác trên một tập bằng chứng có định danh và provenance nhất quán.

---

### 4.2 Multi-Matrix Computational Core

Thay vì chỉ duy trì một ma trận kề đơn lẻ, lõi tính toán sử dụng hệ ma trận chuyên biệt:

| Ma trận | Kích thước | Chức năng | Kiểu dữ liệu / Bản chất |
| :--- | :--- | :--- | :--- |
| $X$ | $N \times F$ | Entity-feature matrix | Feature representation |
| $S$ | $N \times M$ | Source-evidence matrix | Evidence membership / mapping |
| $A$ | $N \times N$ | Flow adjacency matrix | Boolean hoặc weighted adjacency |
| $D$ | $N \times N$ | Dependency matrix | Boolean hoặc weighted adjacency |
| $T$ | $N \times N$ | Temporal relation matrix | Thời gian hoặc temporal relation |
| $R$ | $N \times N$ | Entity matching score matrix | Numerical / probabilistic |
| $C$ | $N \times N$ | Confidence matrix | Numerical / probabilistic |
| $K$ | $N \times N$ | Contradiction matrix | Boolean hoặc conflict severity |
| $U$ | $N \times N$ | Uncertainty matrix | Numerical / probabilistic |
| $G$ | Graph structure | Integrated evidence graph | Đồ thị tổng hợp có provenance |

---

### 4.3 Recursive Computational Convergence

```text
DFTP-16 COMPUTATIONAL ENGINE
│
├── INPUT SPACE
│   └── Heterogeneous Evidence
│
├── REPRESENTATION SPACE
│   ├── Entity Matrix (X)
│   ├── Source Matrix (S)
│   ├── Temporal Matrix (T)
│   └── Feature Matrix
│
├── COMPUTATION SPACE
│   ├── Similarity Computation
│   ├── Graph Traversal
│   ├── Constraint Computation
│   ├── Temporal Computation
│   ├── Dependency Computation
│   └── Probabilistic Computation
│
├── RECONSTRUCTION SPACE
│   ├── Forward Paths
│   ├── Backward Paths
│   ├── Hidden Flows
│   ├── Dependency Chains
│   ├── Entity Clusters
│   └── Temporal Sequences
│
├── VALIDATION SPACE
│   ├── Consistency
│   ├── Contradiction
│   ├── Confidence
│   ├── Uncertainty
│   └── Coverage
│
└── CONVERGENCE
    ├── Integrated Evidence Graph
    ├── Verified Relationships
    ├── Probable Relationships
    ├── Contradictory Relationships
    └── Unknown / Unresolved Relationships
```

---

### 4.4 Đệ Quy Đến Primitive Operations (Minh Họa Chi Tiết)

Điểm dừng thực sự của quá trình phân rã là khi chạm tới cách thuật toán tạo ra kết quả ở mức nguyên tử. Ví dụ phân rã sâu cho nhánh **16.2 Cross-Source Correlation**:

```text
Cross-Source Correlation (16.2)
│
└── Pairwise Similarity (16.2.4)
    │
    ├── String Similarity
    │   └── Edit Distance
    │       ├── Character Comparison
    │       ├── Substitution Cost
    │       ├── Insertion Cost
    │       ├── Deletion Cost
    │       ├── Minimum Selection
    │       └── Dynamic Programming
    │
    ├── Vector Similarity
    │   └── Cosine Similarity
    │       ├── Element-wise Multiplication
    │       ├── Summation
    │       ├── Squared Magnitude
    │       ├── Square Root
    │       └── Division
    │
    └── Candidate Decision (16.2.5 – 16.2.6)
        ├── Weighted Summation
        ├── Threshold Comparison
        ├── Classification
        └── Decision Recording
```

**Biểu diễn quy hoạch động (Dynamic Programming) bên trong Edit Distance:**

$$D(i, j) = \min \begin{cases} D(i-1, j) + 1 \\ D(i, j-1) + 1 \\ D(i-1, j-1) + c \end{cases}$$

Với chi phí thay thế $c$:

$$c = \begin{cases} 0 & \text{nếu } a_i = b_j \\ 1 & \text{nếu } a_i \neq b_j \end{cases}$$

---

## 5. Computational Primitive Registry

Toàn bộ DFTP-16 được quy về 12 họ phép toán cơ bản dùng chung:

| Nhóm | Primitive Operations |
| :--- | :--- |
| **Linear Algebra** | Addition, Multiplication, Dot Product, Matrix Multiplication |
| **Set Operations** | Union, Intersection, Difference, Membership |
| **Graph Operations** | Traversal, Reachability, Path Enumeration, Closure |
| **String Operations** | Tokenization, Edit Distance, Matching |
| **Statistical Operations** | Mean, Variance, Covariance, Correlation |
| **Temporal Operations** | Ordering, Interval Intersection, Window Join |
| **Optimization** | Argmin, Argmax, Threshold Optimization |
| **Probabilistic Operations** | Likelihood, Posterior, Conditional Probability |
| **Logical Operations** | AND, OR, NOT, Constraint Satisfaction |
| **Information Operations** | Entropy, Information Gain, Uncertainty Reduction |
| **Clustering Operations** | Distance, Assignment, Cluster Validation |
| **Validation Operations** | Invariant Checking, Consistency Checking, Error Detection |

---

## 6. Điều Kiện Hoàn Tất Phân Rã & Lộ Trình Triển Khai

### Tiêu chí nghiệm thu nhánh phân rã

Một nhánh chỉ được xem là phân rã hoàn chỉnh khi thỏa mãn đầy đủ 8 tiêu chí sau:

| Tiêu chí | Điều kiện đạt |
| :--- | :--- |
| **Input** | Xác định được dữ liệu đầu vào |
| **Representation** | Có cấu trúc dữ liệu cụ thể |
| **Algorithm** | Xác định thuật toán thực hiện |
| **Computation** | Có phép tính và trạng thái trung gian |
| **Constraint** | Có điều kiện kiểm tra |
| **Output** | Có kết quả xác định |
| **Complexity** | Có phân tích độ phức tạp |
| **Provenance** | Truy ngược được nguồn tạo kết quả |

> **Quy tắc dừng:** Không tiếp tục chia một phép toán nguyên tử thành các nhánh chỉ để tăng số lượng node. Chỉ phân rã tiếp nếu có thể xác định thêm cơ chế thực thi có ý nghĩa.

### Kết luận kiến trúc & Bước tiếp theo

DFTP-16 cần được xây dựng thành một **Recursive Computational Decomposition System**, trong đó mỗi phân hệ là một mạng lưới thuật toán nội tại, các nhánh có thể tiếp tục phân rã đến *primitive operations*, sau đó hội tụ thông qua một *Unified Evidence Representation* để tạo ra kết quả tái dựng có thể kiểm chứng.

Bản đặc tả này là kiến trúc phân rã cấp sâu hoàn chỉnh ở mức thiết kế (*Design-Level Architecture*). Để chuyển sang giai đoạn thực thi mã nguồn, bước kế tiếp là lập **Algorithm-Level Computational Specification** cho từng nhánh: ma trận đầu vào, công thức tường minh, pseudocode, intermediate state, output, độ phức tạp tính toán (Big-O) và bộ test case kiểm chứng.
