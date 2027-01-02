# ms-virtual-account-corp, ms-report and ms-filerepository

## Diff

````diff
diff --git a/ms-filerepository/config/scripts/db/migration/id/sit/V3.1.20__regular_va_report_formats.sql b/ms-filerepository/config/scripts/db/migration/id/sit/V3.1.20__regular_va_report_formats.sql
new file mode 100644
index 0000000..b934f08
--- /dev/null
+++ b/ms-filerepository/config/scripts/db/migration/id/sit/V3.1.20__regular_va_report_formats.sql
@@ -0,0 +1,21 @@
+-- V3.1.3 supplies the Transaction catalog, report names and access rules.
+-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
+UPDATE file_repository_id.t_fr_file_type ft
+SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
+FROM file_repository_id.t_fr_transaction_type tt
+WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';
+
+INSERT INTO file_repository_id.t_fr_file_type_format
+    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
+SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
+FROM file_repository_id.t_fr_file_type ft
+JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
+CROSS JOIN file_repository_id.t_fr_file_format ff
+WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
+  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
+  AND NOT EXISTS (
+      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
+      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
+  );
diff --git a/ms-filerepository/config/scripts/db/migration/id/sit_id/V3.1.20__regular_va_report_formats.sql b/ms-filerepository/config/scripts/db/migration/id/sit_id/V3.1.20__regular_va_report_formats.sql
new file mode 100644
index 0000000..b934f08
--- /dev/null
+++ b/ms-filerepository/config/scripts/db/migration/id/sit_id/V3.1.20__regular_va_report_formats.sql
@@ -0,0 +1,21 @@
+-- V3.1.3 supplies the Transaction catalog, report names and access rules.
+-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
+UPDATE file_repository_id.t_fr_file_type ft
+SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
+FROM file_repository_id.t_fr_transaction_type tt
+WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';
+
+INSERT INTO file_repository_id.t_fr_file_type_format
+    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
+SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
+FROM file_repository_id.t_fr_file_type ft
+JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
+CROSS JOIN file_repository_id.t_fr_file_format ff
+WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
+  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
+  AND NOT EXISTS (
+      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
+      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
+  );
diff --git a/ms-filerepository/config/scripts/db/migration/id/uat/V3.1.20__regular_va_report_formats.sql b/ms-filerepository/config/scripts/db/migration/id/uat/V3.1.20__regular_va_report_formats.sql
new file mode 100644
index 0000000..b934f08
--- /dev/null
+++ b/ms-filerepository/config/scripts/db/migration/id/uat/V3.1.20__regular_va_report_formats.sql
@@ -0,0 +1,21 @@
+-- V3.1.3 supplies the Transaction catalog, report names and access rules.
+-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
+UPDATE file_repository_id.t_fr_file_type ft
+SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
+FROM file_repository_id.t_fr_transaction_type tt
+WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';
+
+INSERT INTO file_repository_id.t_fr_file_type_format
+    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
+SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
+FROM file_repository_id.t_fr_file_type ft
+JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
+CROSS JOIN file_repository_id.t_fr_file_format ff
+WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
+  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
+  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
+  AND NOT EXISTS (
+      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
+      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
+  );
diff --git a/ms-filerepository/ms-filerepository-svc/src/main/java/com/ocbc/ms/filerepository/websvc/service/query/FileQueryV2Service.java b/ms-filerepository/ms-filerepository-svc/src/main/java/com/ocbc/ms/filerepository/websvc/service/query/FileQueryV2Service.java
index 9f355fa..354ca2d 100644
--- a/ms-filerepository/ms-filerepository-svc/src/main/java/com/ocbc/ms/filerepository/websvc/service/query/FileQueryV2Service.java
+++ b/ms-filerepository/ms-filerepository-svc/src/main/java/com/ocbc/ms/filerepository/websvc/service/query/FileQueryV2Service.java
@@ -10,7 +10,6 @@ import com.ocbc.ms.filerepository.model.dto.request.DownloadRequestDTO;
 import com.ocbc.ms.filerepository.model.dto.request.FileSearchDTO;
 import com.ocbc.ms.filerepository.model.dto.response.DownloadResponseDTO;
 import com.ocbc.ms.filerepository.model.dto.response.FiltersMetadataResponseDTO;
-import com.ocbc.ms.filerepository.model.dto.request.FileSearchDTO;
 import com.ocbc.ms.filerepository.model.enums.*;
 import com.ocbc.ms.filerepository.model.pseudo.ValidatorConfiguration;
 import com.ocbc.ms.filerepository.websvc.config.EntitlementActivateConfig;
@@ -238,9 +237,7 @@ public class FileQueryV2Service {
                     .map(fileConverter::convert);
         }
 
-        List<FileFormatDTO> fileFormatList = fileFormatQueryService.get(
-                PageRequest.of(0, 20, Sort.by(getListOrder("code")))
-        ).getContent().stream().toList();
+        List<FileFormatDTO> fileFormatList = availableFormats();
         if (fileFormatList.isEmpty()) {
             return new PageImpl<>(new ArrayList<>());
         }
@@ -284,10 +281,9 @@ public class FileQueryV2Service {
             return new PageImpl<>(new ArrayList<>());
         }
 
-        if (!isStaff && fileSearch.getFileTypeCodeList().isEmpty()) {
-            List<FileFormatDTO> fileFormatList = fileFormatQueryService.get(
-                    PageRequest.of(0, 20, Sort.by(getListOrder("code")))
-            ).getContent().stream().toList();
+        if (!isStaff && CollectionUtils.isEmpty(fileSearch.getFileTypeCodeList())) {
+            List<FileFormatDTO> fileFormatList = availableFormats();
+            if (fileFormatList.isEmpty()) return Page.empty(pageable);
 
             fileSearch.setFileTypeCodeList(fileFormatList.stream().map(FileFormatDTO::getCode).toList());
         }
@@ -301,6 +297,7 @@ public class FileQueryV2Service {
             }
 
             addTransactionTypeCodeList(fileSearch, fileTypeList, transactionTypeSet, isStaff);
+            if (CollectionUtils.isEmpty(fileSearch.getTransactionTypeCodeList())) return Page.empty(pageable);
         }
 
         log.info("[search] Find in t_fr_file");
@@ -399,32 +396,26 @@ public class FileQueryV2Service {
         return finalFileList;
     }
 
-    private void addTransactionTypeCodeList(SearchDTO fileSearch, List<FileTypeDTO> fileTypeList, HashSet<String> transactionTypeSet, Boolean isStaff) {
-        if (CollectionUtils.isEmpty(fileSearch.getTransactionTypeCodeList())) {
-            for (FileTypeDTO fileTypeDTO : fileTypeList) {
-                TransactionTypeDTO transactionType = fileTypeDTO.getTransactionType();
-                if (null != transactionType) {
-                    String code = transactionType.getCode();
-                    if (StringUtils.isNotBlank(code)) {
-                        transactionTypeSet.add(code);
-                    }
-                }
-            }
-            fileSearch.setTransactionTypeCodeList(new ArrayList<>(transactionTypeSet));
-        }
+    // V2 filters fileFormat, not the report code. Use the same catalog as /v2/files/metadata.
+    private List<FileFormatDTO> availableFormats() {
+        return fileFormatQueryService.get(Pageable.unpaged(Sort.by(getListOrder("code")))).getContent();
+    }
 
-        if(!isStaff) {
-            for (FileTypeDTO fileTypeDTO : fileTypeList) {
-                TransactionTypeDTO transactionType = fileTypeDTO.getTransactionType();
-                if (null != transactionType && transactionType.getDescription().equals(fileSearch.getTransactionTypeCodeList().getFirst())) {
-                    String code = transactionType.getCode();
-                    if (StringUtils.isNotBlank(code)) {
-                        transactionTypeSet.add(code);
-                    }
-                }
+    private void addTransactionTypeCodeList(SearchDTO search, List<FileTypeDTO> entitledTypes,
+                                            Set<String> codes, boolean staff) {
+        List<String> selected = search.getTransactionTypeCodeList();
+        boolean all = CollectionUtils.isEmpty(selected);
+        if (!all && staff) return;
+        if (!all) codes.retainAll(selected);
+        for (FileTypeDTO fileType : entitledTypes) {
+            TransactionTypeDTO type = fileType.getTransactionType();
+            if (type == null || StringUtils.isBlank(type.getCode())) continue;
+            if (all || selected.contains(type.getCode())
+                    || type.getDescription() != null && selected.contains(type.getDescription())) {
+                codes.add(type.getCode());
             }
-            fileSearch.setTransactionTypeCodeList(new ArrayList<>(transactionTypeSet));
         }
+        search.setTransactionTypeCodeList(new ArrayList<>(codes));
     }
 
     private String getFilePath(Map<String, Integer> fileNames, UUID processId, File file) {
@@ -725,7 +716,7 @@ public class FileQueryV2Service {
         int maxSearchDefaultMonths = fileRepositoryProperties.getMaxSearchDefaultMonths();
         List<String> transactionTypesDropdown = Arrays.stream(fileRepositoryProperties.getTransactionTypesIdDropdown().split(",")).toList();
         List<FileTypeDTO> fileTypeList = Boolean.TRUE.equals(isStaff) ? fileTypeQuery.getBasedOnStaffEntitlement(false): fileTypeQuery.getBasedOnCustomerEntitlement(false);
-        List<FileFormatDTO> fileFormatList = fileFormatQueryService.get(Pageable.unpaged(Sort.by(getListOrder("code")))).getContent().stream().toList();
+        List<FileFormatDTO> fileFormatList = availableFormats();
         List<TransactionTypeDTO> transactionTypeList = transactionTypeQuery.getByCodeList(transactionTypesDropdown);
 
         SearchDTO fileSearch = new SearchDTO();
diff --git a/ms-filerepository/ms-filerepository-svc/src/test/java/com/ocbc/ms/filerepository/websvc/service/query/RegularVaFileSearchTest.java b/ms-filerepository/ms-filerepository-svc/src/test/java/com/ocbc/ms/filerepository/websvc/service/query/RegularVaFileSearchTest.java
new file mode 100644
index 0000000..1bfd9af
--- /dev/null
+++ b/ms-filerepository/ms-filerepository-svc/src/test/java/com/ocbc/ms/filerepository/websvc/service/query/RegularVaFileSearchTest.java
@@ -0,0 +1,50 @@
+package com.ocbc.ms.filerepository.websvc.service.query;
+
+import com.ocbc.ms.filerepository.model.dto.*;
+import com.ocbc.ms.filerepository.websvc.config.FileRepositoryProperties;
+import com.ocbc.ms.filerepository.websvc.converter.entity.FileConverter;
+import com.ocbc.ms.filerepository.websvc.repository.FileRepository;
+import org.junit.jupiter.api.Test;
+import org.springframework.data.domain.PageImpl;
+import org.springframework.data.domain.Pageable;
+
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.*;
+import static org.mockito.Mockito.*;
+
+class RegularVaFileSearchTest {
+    @Test
+    void customerSearchAcceptsCategoryOrCodeAndUsesAllAvailableFormats() {
+        var properties = new FileRepositoryProperties();
+        properties.setUseFileTypeMappingV2(true);
+        properties.setExtraTransactionTypes("TR_RPT_ALL");
+        var types = mock(FileTypeQueryService.class);
+        var formats = mock(FileFormatQueryService.class);
+        var files = mock(FileRepository.class);
+        var transaction = TransactionTypeDTO.builder().code("RPT_TYP_TRX").description("Transaction").build();
+        when(types.getBasedOnCustomerEntitlement(false)).thenReturn(List.of(
+                FileTypeDTO.builder().transactionType(transaction).code("ADMRPT010").build()));
+        when(formats.get(any(Pageable.class))).thenAnswer(call -> {
+            assertTrue(call.<Pageable>getArgument(0).isUnpaged());
+            return new PageImpl<>(List.of(FileFormatDTO.builder().code("pdf").build(),
+                    FileFormatDTO.builder().code("csv").build()));
+        });
+        when(files.findCustomV2(any(), any(), eq(false))).thenReturn(List.of());
+        var service = FileQueryV2Service.builder().fileRepository(files).fileTypeQuery(types)
+                .fileConverter(mock(FileConverter.class))
+                .fileFormatQueryService(formats).fileRepositoryProperties(properties).build();
+        for (String category : List.of("Transaction", "RPT_TYP_TRX")) {
+            var search = new SearchDTO();
+            search.setTransactionTypeCodeList(List.of(category));
+            service.search(search, false);
+            assertEquals(List.of("RPT_TYP_TRX"), search.getTransactionTypeCodeList());
+            assertEquals(List.of("pdf", "csv"), search.getFileTypeCodeList());
+        }
+        var other = new SearchDTO();
+        other.setTransactionTypeCodeList(List.of("Unrelated"));
+        other.setFileTypeCodeList(List.of("pdf"));
+        assertTrue(service.search(other, false).isEmpty());
+        verify(files, times(2)).findCustomV2(any(), any(), eq(false));
+    }
+}
diff --git a/ms-report/docs/id/regular-va.md b/ms-report/docs/id/regular-va.md
new file mode 100644
index 0000000..73cb870
--- /dev/null
+++ b/ms-report/docs/id/regular-va.md
@@ -0,0 +1,69 @@
+# Laporan VA Regular Indonesia
+
+## Konfigurasi
+
+- Gunakan migrasi ms-report ID V2.00 dan V2.07 di config/db.migration/id/additional_id. Template pelanggan menggunakan entitlement ADMRPTC010 dan ADMRPTC011. Kategori VirtualAccount menunjuk ke tipe Transaction. Pastikan cache template sudah mengambil data migrasi.
+- Untuk ms-virtual-account-corp gunakan migrasi ID sampai V1.20 serta konfigurasi va.regular sesuai docs/mva-id.md. Sinkronkan binding dari Virtual Account Setup BBO. Kontrak api-subs saat ini belum menyediakan endpoint daftar setup.
+- report.regular-va.base-url mengarah ke service VA, default http://ms-virtual-account-detail-corp:8080. Gunakan URL dasar yang sesuai deployment tanpa /v1.
+- Di ms-filerepository gunakan master V3.1.3 kemudian migrasi V3.1.20 pada jalur Flyway ID yang aktif. Sumber untuk sit, sit_id dan uat disediakan terpisah sesuai struktur repo. Terapkan satu jalur sesuai environment. Migrasi mengisi tier kosong dengan 1 dan menghubungkan kedua tipe file dengan master format pdf dan csv. Pastikan kedua format sudah aktif dan lokasi migrasi deployment memuat skrip tersebut.
+- Gunakan ms.common.report.file-upload.remote-upload-url untuk upload customer ke /v2/files dengan store policy DEFAULT_ID_S3. Nilai default report.regular-va.download-url memakai ms.host.filerepository ditambah /v2/files/content. Bila ada override lama, arahkan ke endpoint customer yang sama.
+
+## File Repository
+
+| Laporan | Entitlement ms-report | File type dan report ID di File Repository | Kategori |
+| --- | --- | --- | --- |
+| Transaction History | ADMRPTC010 | ADMRPT010 | RPT_TYP_TRX |
+| Member Summary | ADMRPTC011 | ADMRPT011 | RPT_TYP_TRX |
+
+Selain akses MVA dan template, pengguna perlu hak VIEW File Repository dan hak atas tipe file terkait. Gunakan katalog File Repository ID untuk izin tersebut. Kode template customer memiliki arti berbeda pada katalog lama. Konfigurasi ID V2 juga perlu menyertakan RPT_TYP_TRX dalam daftar kategori dan extra transaction types dropdown.
+
+Upload asinkron mengirim multipart inputFile dan uploadRequest. Respons 201 baru dianggap berhasil bila file.status bernilai UPLOAD_SUCCESS dan file.id adalah UUID. Status UPLOAD_FAILED tidak menghasilkan ID unduhan. Pengambilan ulang menggunakan POST /v2/files/content dengan id dari hasil upload untuk memeriksa ulang akses pengguna, termasuk ketika hasil juga tersimpan di ms-report.
+
+GET /v2/files/metadata menyediakan pilihan kategori, nama laporan dan format. Contoh body POST /v2/files/search berikut mencari Transaction History. Gunakan ADMRPT011 untuk Member Summary. Kategori menerima Transaction atau RPT_TYP_TRX.
+
+    {"transactionTypeCodeList":["Transaction"],"fileTypeCodeList":["pdf","csv"],"fileStatuses":["UPLOAD_SUCCESS"],"detail":{"reportId":"ADMRPT010"}}
+
+## Pilihan laporan
+
+Pakai header customer Indonesia yang sama untuk semua panggilan. GET /v1/report-name-detail/list menampilkan template sesuai entitlement. Pilih id dari reportNameTemplateDTO menurut cd dan settings.fileUploadRequestDTO.mimeType. GET /v1/regular-va/company-code/list mengembalikan array code dan label yang boleh diakses. Pertahankan nol di depan code.
+
+| Laporan | Format | templateKey | Alias |
+| --- | --- | --- | --- |
+| Regular Virtual Account Transaction History | PDF | 518e1d2c-7f8c-4e63-bdd5-f3e9d1bc2d27 | ADMRPTC010_PDF |
+| Regular Virtual Account Transaction History | CSV | 09dcf220-c3a7-4fd7-881b-50d686cad35b | ADMRPTC010_CSV |
+| Regular Virtual Account Member Summary | PDF | 29a03fec-b853-40fc-b9da-0dfafb71d039 | ADMRPTC011_PDF |
+| Regular Virtual Account Member Summary | CSV | dac598f6-7576-45b0-a689-764eb6a12edd | ADMRPTC011_CSV |
+
+## Unduhan
+
+POST /v1/generate-report-sync menerima JSON dan mengembalikan byte PDF atau CSV. Ambil nama file dari Content-Disposition. Kirim filter saja. Identitas pencetak berasal dari sesi. Service mengambil semua baris yang sesuai dari VA.
+
+Contoh Transaction History dengan rentang tanggal eksplisit, maksimal 90 hari termasuk kedua tanggal. Hilangkan kedua tanggal untuk T-7 sampai T di Jakarta. Tanggal di masa depan dan sebelum T dikurangi satu tahun ditolak.
+
+```json
+{
+  "templateKey": "ADMRPTC010_PDF",
+  "parameters": {
+    "P_VA_CODE": "8888",
+    "P_FROM_DATE": "2026-09-01",
+    "P_TO_DATE": "2026-09-30"
+  }
+}
+```
+
+Contoh Member Summary untuk daftar terkini. PDF mencetak tanggal Jakarta saat laporan dibuat.
+
+```json
+{
+  "templateKey": "ADMRPTC011_CSV",
+  "parameters": { "P_VA_CODE": "8888" }
+}
+```
+
+POST /v1/generate-report-async menerima body yang sama. Gunakan requestId dari respons untuk GET /v1/report-result/{requestId} dan GET /v1/report-result/{requestId}/result. Akses dibatasi ke pengguna dan organisasi pembuat selama satu tahun. File Repository mengatur retensi fisik. POST /v1/generate-report-async-wait mengembalikan file bila siap, atau report-request-id untuk mengambil hasil sesudah timeout. File sinkron dikirim langsung dan hanya dapat diambil ulang jika penyimpanan hasil diaktifkan.
+
+## Sumber dan batasan
+
+- Transaction History menggunakan va_number, va_name, remark1 sampai remark3 dan amount dari getreport. transaction_date saat ini berasal dari TIME_OF_INSERT. DAO provider menggunakan YYYYDDD untuk filter, sehingga pergantian tahun perlu diverifikasi pada provider. channel, transaction_code dan transaction_description dipakai bila tersedia. Nilai mata uang dalam transaction_type tidak dicetak sebagai jenis transaksi.
+- Member Summary menggunakan virtual_account_no, virtual_account_name, bill_description, bill_amount dan submit_date dari getmemberva serta konfirmasi yang belum tereplikasi. Kode member di CSV diawali apostrof. Jenis nasabah dan nama perusahaan mengikuti metadata yang tersedia. Kolom tanpa data dibiarkan kosong.
+- Laporan kosong tetap memuat header. Kegagalan akses, respons provider tidak valid dan kegagalan upload berakhir dengan kesalahan.
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/config/RegularVaReportConfig.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/config/RegularVaReportConfig.java
index 092482f..103c994 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/config/RegularVaReportConfig.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/config/RegularVaReportConfig.java
@@ -2,18 +2,28 @@ package com.ocbc.ms.report.config;
 
 import com.ocbc.ms.report.service.ITransactionReportService;
 import com.ocbc.ms.report.service.id.RegularVaHistoryReport;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
 import org.springframework.context.annotation.Bean;
 import org.springframework.context.annotation.Configuration;
 
 @Configuration(proxyBeanMethods = false)
 public class RegularVaReportConfig {
-    @Bean(RegularVaHistoryReport.PDF_TEMPLATE)
+    @Bean("ADMRPTC010_PDF")
     public ITransactionReportService regularVaPdf(RegularVaHistoryReport renderer) {
-        return request -> renderer.render(request, true);
+        return request -> renderer.render(request, RegularVaTemplate.HISTORY_PDF);
     }
 
     @Bean("ADMRPTC010_CSV")
     public ITransactionReportService regularVaCsv(RegularVaHistoryReport renderer) {
-        return request -> renderer.render(request, false);
+        return request -> renderer.render(request, RegularVaTemplate.HISTORY_CSV);
+    }
+    @Bean("ADMRPTC011_PDF")
+    public ITransactionReportService regularVaMemberPdf(RegularVaHistoryReport renderer) {
+        return request -> renderer.render(request, RegularVaTemplate.MEMBER_PDF);
+    }
+
+    @Bean("ADMRPTC011_CSV")
+    public ITransactionReportService regularVaMemberCsv(RegularVaHistoryReport renderer) {
+        return request -> renderer.render(request, RegularVaTemplate.MEMBER_CSV);
     }
 }
\ No newline at end of file
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/adapter/elixir/ReportServiceFileUpload.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/adapter/elixir/ReportServiceFileUpload.java
index 78650a3..87349d8 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/adapter/elixir/ReportServiceFileUpload.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/adapter/elixir/ReportServiceFileUpload.java
@@ -5,6 +5,7 @@ import java.time.LocalDateTime;
 import java.util.*;
 
 import com.ocbc.ms.report.model.enums.EntitlementClientType;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
 import org.apache.logging.log4j.util.Strings;
 import org.modelmapper.ModelMapper;
 import org.springframework.core.io.ByteArrayResource;
@@ -54,6 +55,9 @@ public class ReportServiceFileUpload {
 		} 
 		catch (Exception e) {
 			jobMessageDTO.getReportResultDTO().setStatus(ReportStatus.FAILED_FILE_UPLOAD);
+            if (RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey()) != null) {
+                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA repository upload failed");
+            }
 			log.error("Exception when uploading result: " + e, e);
 			throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Exception when uploading result: " + e);
 		}
@@ -70,7 +74,9 @@ public class ReportServiceFileUpload {
 		//Construct Rest entity Body
 		String fileName = uploadRequestDTO.getFile().getName();
 		HttpHeaders filePartHeaders = new HttpHeaders();
-		filePartHeaders.setContentType(MediaType.APPLICATION_OCTET_STREAM);
+        var va = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey());
+        filePartHeaders.setContentType(va == null ? MediaType.APPLICATION_OCTET_STREAM
+                : MediaType.parseMediaType(uploadRequestDTO.getMimeType()));
 		HttpEntity<ByteArrayResource> filePart = new HttpEntity<>(new ByteArrayResource(result.getResult()) {
 			@Override
 			public String getFilename() {
@@ -92,6 +98,22 @@ public class ReportServiceFileUpload {
 				key->{if(!key.equalsIgnoreCase("CONTENT-TYPE"))headers.add(key, reportJobRequest.getHeaders().get(key));});
 		headers.remove("host");
 		HttpEntity<MultiValueMap<String, Object>> requestEntity = new HttpEntity<>(body, headers);
+        if (va != null) {
+            var response = restTemplateClient.postForEntity(property.getFileUpload().getRemoteUploadUrl(),
+                    requestEntity, byte[].class);
+            if (!response.getStatusCode().is2xxSuccessful() || response.getBody() == null) {
+                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Missing file receipt");
+            }
+            // FileV2Controller returns 201 even when storage has failed. Never publish a failed file ID.
+            var file = reportObjectMapper.readTree(new String(response.getBody(), java.nio.charset.StandardCharsets.UTF_8))
+                    .path("file");
+            String id = file.path("id").asText("");
+            if (!"UPLOAD_SUCCESS".equals(file.path("status").asText()) || !UUID.fromString(id).toString().equalsIgnoreCase(id)) {
+                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Invalid file receipt");
+            }
+            result.getResultDetails().put(RegularVaTemplate.FILE_ID, id);
+            return uploadRequestDTO;
+        }
 		MappingJackson2HttpMessageConverter converter =
 				new MappingJackson2HttpMessageConverter();
 		converter.setSupportedMediaTypes(Arrays.asList(
@@ -117,6 +139,10 @@ public class ReportServiceFileUpload {
 				.map(FileDTO::getName)
 				.orElse(null);
 		ReportTemplateDTO reportTemplateDTO = jobMessageDTO.getReportTemplateDTO();
+        var va = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey());
+        if (va != null) {
+            fileName = Objects.requireNonNull(jobMessageDTO.getReportResultDTO().getFileName());
+        }
 		UploadRequestDTO uploadRequestDTO = mergeUploadRequestDTO(
 				reportTemplateDTO.getSettings().getFileUploadRequestDTO(),
 				jobMessageDTO.getReportRequestDTO().getFileUploadRequestDTO());
@@ -131,7 +157,20 @@ public class ReportServiceFileUpload {
 			fileDetail.forEach((k, v) -> 
 				fileDetail.put(k, helper.transformParameters((String) v, jobMessageDTO)));
 		}
-		fileDTO.setFileDate(LocalDateTime.now());
+        if (va != null) {
+            String type = va.repositoryType();
+            String format = va.pdf ? "pdf" : "csv";
+            fileDetail.put("transactionType", "RPT_TYP_TRX");
+            fileDetail.put("fileType", type);
+            fileDetail.put("reportId", type);
+            fileDetail.put("reportCode", type);
+            fileDetail.put("fileFormat", format);
+            fileDetail.put("contentFileExtension", format);
+            uploadRequestDTO.setKind("report");
+            fileDTO.setFileDate(LocalDateTime.now(java.time.ZoneId.of("Asia/Jakarta")));
+        } else {
+            fileDTO.setFileDate(LocalDateTime.now());
+        }
 		fileDTO.setDetail(fileDetail);
 		uploadRequestDTO.setFile(fileDTO);
 		
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/config/ReportConfiguration.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/config/ReportConfiguration.java
index f298778..4499a0d 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/config/ReportConfiguration.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/config/ReportConfiguration.java
@@ -1,6 +1,6 @@
 package com.ocbc.ms.report.core.config;
 
-import java.util.HashMap;
+import java.util.concurrent.ConcurrentHashMap;
 import java.util.Map;
 import java.util.UUID;
 import java.util.concurrent.CountDownLatch;
@@ -25,7 +25,7 @@ import com.ocbc.ms.report.model.dto.ReportResultDTO;
 public class ReportConfiguration {
 	@Bean
 	public Map<UUID, Pair<CountDownLatch, ReportResultDTO>> reportResultMap() {
-		return new HashMap<>();
+		return new ConcurrentHashMap<>();
 	}
 	
 	@Bean
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/utils/ReportServiceHelper.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/utils/ReportServiceHelper.java
index e55db46..79aa083 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/utils/ReportServiceHelper.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/utils/ReportServiceHelper.java
@@ -13,6 +13,9 @@ import com.ocbc.ms.report.model.dto.*;
 import com.ocbc.ms.report.model.dto.external.CorporateAccountDetailVO;
 import com.ocbc.ms.report.model.enums.*;
 import com.ocbc.ms.report.service.ReportEntitlementService;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import org.springframework.http.ContentDisposition;
+import org.springframework.http.MediaType;
 import com.ocbc.ms.report.service.command.ReportResultCommandService;
 import com.ocbc.ms.report.service.notification.ReportNotificationService;
 import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
@@ -121,7 +124,21 @@ public class ReportServiceHelper {
 		return isLatchExists;
 	}
 	
+    // An async-wait timeout removes the entry atomically. A late result must go to File Repository.
+    public boolean deliverRegularVa(ReportResultDTO result) {
+        var delivered = reportResultMap.computeIfPresent(result.getRequestId(),
+                (id, waiting) -> Pair.of(waiting.getFirst(), result));
+        if (delivered == null) return false;
+        delivered.getFirst().countDown();
+        return true;
+    }
+
 	public void resultCompleted(ReportResultDTO result) {
+        if (result.getReportJobRequest() != null
+                && RegularVaTemplate.find(result.getReportJobRequest().getTemplateKey()) != null) {
+            deliverRegularVa(result);
+            return;
+        }
 		UUID requestId = result.getRequestId();
 		if (!isLatchExists(requestId)) {
 			log.debug("In memory CountDownLatch is not found for, requestId: {}", requestId); // Server restarted, waiting request will not receive data
@@ -559,7 +576,18 @@ public class ReportServiceHelper {
     	HttpHeaders header = new HttpHeaders();
 		header.set("Access-Control-Expose-Headers", "report-status");
     	header.setCacheControl(CacheControl.noCache().getHeaderValue());
-    	header.set("report-result-id", result.getId().toString());
+    	String name = result.getResultDetails() == null ? null : result.getResultDetails().get(RegularVaTemplate.FILE_NAME);
+        if (result.getReportJobRequest() != null && RegularVaTemplate.find(result.getReportJobRequest().getTemplateKey()) != null) {
+            header.setAccessControlExposeHeaders(List.of("report-status", "report-request-id"));
+            header.setCacheControl(CacheControl.noStore().getHeaderValue());
+        }
+        if (name != null && name.matches("[0-9_]+Regular_Virtual_Account_[A-Za-z_]+_[0-9]+[.](pdf|csv)")) {
+            header.setContentType(name.endsWith(".pdf") ? MediaType.APPLICATION_PDF : MediaType.parseMediaType("text/csv;charset=UTF-8"));
+            header.setContentDisposition(ContentDisposition.attachment().filename(name).build());
+            header.setAccessControlExposeHeaders(List.of("report-status", "Content-Disposition", "report-request-id"));
+            header.setCacheControl(CacheControl.noStore().getHeaderValue());
+        }
+        header.set("report-result-id", result.getId().toString());
     	header.set("report-request-id", result.getRequestId().toString());
     	header.set("report-status", result.getStatus().getValue());
     	header.set("report-result-detail", 
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/ReportService.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/ReportService.java
index 106d484..9f15ddc 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/ReportService.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/ReportService.java
@@ -8,6 +8,8 @@ import com.ocbc.ms.report.model.dto.*;
 import com.ocbc.ms.report.model.dto.external.CorporateAccountDetailVO;
 import com.ocbc.ms.report.model.enums.*;
 import com.ocbc.ms.report.registry.ReportGeneratorRegistry;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
 import com.ocbc.ms.report.service.command.ReportResultCommandService;
 import com.ocbc.ms.report.service.id.generate_report.GenerateReportAsyncService;
 import com.ocbc.ms.report.service.partitioner.PartitionerService;
@@ -40,6 +42,7 @@ public class ReportService implements IReportService {
 	private  ReportResultCommandService reportResultCommandService;
     private final Map<String, ITransactionReportService> transactionReportServiceMap;
     private final ReportGeneratorRegistry registry;
+    private final RequestSynchronizationManager caller;
 
 	private Map<UUID, Pair<CountDownLatch, ReportResultDTO>> reportResultMap;
 
@@ -50,6 +53,9 @@ public class ReportService implements IReportService {
 	@Override
 	public ReportResultDTO registerSync(@Valid ReportRequestDTO request, String partitionerName,
 			EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
+            return generateReportSync(request, null, entitlementClientType);
+        }
 		log.debug("triggerType: SYNC, request: {}, partitionerName: {}, entitlementClientType: {}", 
 				request, partitionerName, entitlementClientType);
 
@@ -66,6 +72,9 @@ public class ReportService implements IReportService {
 
 	@Override
 	public ReportResultDTO registerAsyncWait(@Valid ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
+            return generateReportAsyncWait(request, null, entitlementClientType);
+        }
 		log.debug("ReportTriggerType.ASYNC_WAIT request: {}, partitionerName: {}, entitlementClientType: {}", 
 				request, partitionerName, entitlementClientType);
 
@@ -95,6 +104,9 @@ public class ReportService implements IReportService {
 	@Override
 	public ReportResultDTO registerAsync(@Valid ReportRequestDTO request, String partitionerName,
 			EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
+            return generateReportAsync(request, null, entitlementClientType);
+        }
 		log.debug("ReportTriggerType.ASYNC request: {}, partitionerName: {}, entitlementClientType: {}", 
 				request, partitionerName, entitlementClientType);
 
@@ -114,6 +126,9 @@ public class ReportService implements IReportService {
         log.debug("Start generate: reportCode - {}", request.getTemplateKey());
 
         String beanName = request.getTemplateKey();
+        if (RegularVaTemplate.find(beanName) != null) {
+            return generateReportSync(request, null, EntitlementClientType.CUSTOMER);
+        }
         ITransactionReportService service = transactionReportServiceMap.get(beanName);
         if (Objects.isNull(service)) {
             IReportGenerator generator = registry.getGenerator(beanName);
@@ -127,6 +142,7 @@ public class ReportService implements IReportService {
 
 	@Override
 	public ReportResultDTO generateReportAsyncWait(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
 		log.debug("Start generate ASYNC_WAIT: request - {}", request);
 
 		// init
@@ -138,12 +154,19 @@ public class ReportService implements IReportService {
 		jobMessageDTO = jobMessageDTOs.getFirst();
 		initResult(jobMessageDTO.getReportRequestDTO()); // store request
 
-		generateReportAsyncService.executeAsync(jobMessageDTO);
-		return awaitResult(jobMessageDTO, helper.getEffectiveTimeout(jobMessageDTO));
+        try {
+            long timeout = helper.getEffectiveTimeout(jobMessageDTO);
+            generateReportAsyncService.executeAsync(jobMessageDTO);
+            return awaitResult(jobMessageDTO, timeout);
+        } catch (RuntimeException e) {
+            reportResultMap.remove(jobMessageDTO.getReportRequestDTO().getId());
+            throw e;
+        }
 	}
 
 	@Override
 	public ReportResultDTO generateReportAsync(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
 		ReportResultDTO response = null;
 		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.ASYNC, entitlementClientType);
 		//WIP need to create partition model for creating report
@@ -157,6 +180,7 @@ public class ReportService implements IReportService {
 
 	@Override
 	public ReportResultDTO generateReportSync(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
 		log.info("triggerType: SYNC, request: {}, partitionerName: {}, entitlementClientType: {}",
 				request, partitionerName, entitlementClientType);
 
@@ -167,6 +191,13 @@ public class ReportService implements IReportService {
 		initResult(jobMessageDTO.getReportRequestDTO()); // store partitioned request
 
 		// process
+        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
+            var result = generateReportAsyncService.executeSync(jobMessageDTO);
+            if (result.getStatus() != ReportStatus.SUCCESS || result.getResult() == null) {
+                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA generation failed");
+            }
+            return result;
+        }
 		generateReportAsyncService.executeSync(jobMessageDTO); // always single for sync, result is ignored
 		return awaitResult(jobMessageDTO, helper.getEffectiveResourceTimeout(request));
 	}
@@ -175,10 +206,23 @@ public class ReportService implements IReportService {
 			EntitlementClientType entitlementClientType) {
 
 		// init
-		Map<String, String> reportParameters = request.getParameters();
+		RegularVaTemplate va = RegularVaTemplate.find(request.getTemplateKey());
+        if (va != null) {
+            va.prepare(request, caller, entitlementClientType);
+            entitlementClientType = EntitlementClientType.CUSTOMER;
+        }
+        Map<String, String> reportParameters = request.getParameters();
 		ReportTemplateDTO reportTemplateDTO = templateService.getReportTemplateIdOrCode(request.getTemplateKey());
 		ReportTemplateSettingDTO templateSettingDTO = reportTemplateDTO.getSettings();
 		String entitlementCode = templateSettingDTO.getEntitlementCode();
+        if (va == null && ("ADMRPTC010".equals(reportTemplateDTO.getCode()) || "ADMRPTC011".equals(reportTemplateDTO.getCode()))) {
+            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Select a Regular VA format from the report list");
+        }
+        if (va != null && (!va.code.equals(reportTemplateDTO.getCode()) || !va.code.equals(entitlementCode)
+                || templateSettingDTO.getFileUploadRequestDTO() == null
+                || !(va.pdf ? "application/pdf" : "text/csv").equals(templateSettingDTO.getFileUploadRequestDTO().getMimeType()))) {
+            throw new GenericBadException(ReportErrorCode.MISSING_CONFIGURATION, "Invalid Regular VA template settings");
+        }
 		UUID fileFormatId = templateSettingDTO.getFileFormatId();
 		String accountCheckFlag = templateSettingDTO.getAccountCheck();
 		String accountTokenId = ReportServiceHelper.getRequestAccountTokenId(reportTemplateDTO, request);
@@ -193,6 +237,9 @@ public class ReportService implements IReportService {
 		if (request.getTriggerChannel() == null)
 			request.setTriggerChannel(ReportTriggerChannel.CFO);
 
+        if (va != null) helper.getEffectiveTimeout(JobMessageDTO.builder()
+                .reportTemplateDTO(reportTemplateDTO).reportRequestDTO(request).build());
+
 		// Super User is always entitled
 		if (helper.isSuperUser()) {
 			log.debug("True. SuperUser Entitled");
@@ -235,14 +282,16 @@ public class ReportService implements IReportService {
 		// save to DB
 		ReportResultDTO reportResultDTO = ReportResultDTO.builder()
 				.requestId(request.getId())
-				.reportJobRequest(request)
+				.reportJobRequest(RegularVaTemplate.find(request.getTemplateKey()) == null ? request
+                        : request.toBuilder().headers(Collections.emptyMap()).build())
 				.build();
 		reportResultDTO.setStatusCode(StatusCode.ACTIVE);
 		reportResultDTO = reportResultCommandService.save(reportResultDTO);
 
 		// add to resultMap
 		Pair<CountDownLatch, ReportResultDTO> resultPair = Pair.of(new CountDownLatch(1), reportResultDTO);
-		if (!ReportTriggerType.ASYNC.equals(request.getTriggerType())) {
+		if (!ReportTriggerType.ASYNC.equals(request.getTriggerType())
+                && !(request.getTriggerType() == ReportTriggerType.SYNC && RegularVaTemplate.find(request.getTemplateKey()) != null)) {
 			reportResultMap.put(request.getId(), resultPair); // put in map for async process
 		}
 		return resultPair;
@@ -265,10 +314,12 @@ public class ReportService implements IReportService {
 		}
 		log.debug("await latched, requestId: {}, completed: {}", requestId, completed);
 
-		if (completed) {
-			resultPair = reportResultMap.get(requestId); // use latest result updated by other thread
-		}
-		reportResultMap.remove(requestId); // always clear object
+        if (RegularVaTemplate.find(reportRequestDTO.getTemplateKey()) != null) {
+            resultPair = reportResultMap.remove(requestId);
+        } else {
+            if (completed) resultPair = reportResultMap.get(requestId);
+            reportResultMap.remove(requestId);
+        }
 
 		// return as failed if generation not success
 		ReportResultDTO reportResultDTO = resultPair.getSecond();
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaClient.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaClient.java
new file mode 100644
index 0000000..3ebfbf2
--- /dev/null
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaClient.java
@@ -0,0 +1,96 @@
+package com.ocbc.ms.report.service.id;
+
+import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
+import com.ocbc.ms.core.exception.GenericBadException;
+import com.ocbc.ms.report.model.dto.ReportRequestDTO;
+import com.ocbc.ms.report.model.enums.ReportErrorCode;
+import org.springframework.beans.factory.annotation.Value;
+import org.springframework.core.ParameterizedTypeReference;
+import org.springframework.http.*;
+import org.springframework.stereotype.Service;
+import org.springframework.web.client.RestClientException;
+import org.springframework.web.client.RestTemplate;
+
+import java.math.BigDecimal;
+import java.util.List;
+import java.util.Map;
+import java.util.UUID;
+
+@Service
+public class RegularVaClient {
+    private final RestTemplate http;
+    private final String url;
+    private final String downloadUrl;
+
+    public RegularVaClient(RestTemplate restTemplateClient,
+            @Value("${report.regular-va.base-url:http://ms-virtual-account-detail-corp:8080}") String baseUrl,
+            @Value("${report.regular-va.download-url:${ms.host.filerepository:}/v2/files/content}") String downloadUrl) {
+        this.downloadUrl = downloadUrl;
+        this.http = restTemplateClient;
+        this.url = baseUrl.replaceAll("/+$", "") + "/v1/mva/report/";
+    }
+
+    @JsonIgnoreProperties(ignoreUnknown = true)
+    record Response<T>(String status, List<T> data) {}
+    public record Company(String code, String label) {}
+    record Filter(String company, String fromDate, String toDate) {}
+    record Member(String company, String memberCode, String memberName, String period, BigDecimal amount,
+                  String submitted, String customerType) {}
+
+    public List<Company> companies(Map<String, String> headers) {
+        return post("company-code/list", Map.of(), headers, new ParameterizedTypeReference<Response<Company>>() {});
+    }
+
+    public byte[] download(String fileId, boolean pdf, Map<String, String> source) {
+        HttpHeaders headers = new HttpHeaders();
+        RegularVaTemplate.forward(source).forEach(headers::set);
+        headers.setContentType(MediaType.APPLICATION_JSON);
+        headers.setAccept(List.of(MediaType.APPLICATION_OCTET_STREAM));
+        try {
+            var result = http.postForEntity(downloadUrl, new HttpEntity<>(Map.of("id", UUID.fromString(fileId)), headers),
+                    byte[].class);
+            byte[] data = result.getBody();
+            if (result.getStatusCode().is2xxSuccessful() && data != null && data.length >= 4
+                    && (pdf ? data[0] == '%' && data[1] == 'P' && data[2] == 'D' && data[3] == 'F'
+                            : data[0] == '"' && data[1] == '"' && data[2] == '\r' && data[3] == '\n')) {
+                return data;
+            }
+        } catch (RestClientException | IllegalArgumentException e) {
+            throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA file unavailable");
+        }
+        throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Invalid Regular VA file");
+    }
+
+    List<RegularVaHistoryReport.Row> history(ReportRequestDTO request) {
+        return post("regular/transaction-history", filter(request), request.getHeaders(),
+                new ParameterizedTypeReference<Response<RegularVaHistoryReport.Row>>() {});
+    }
+
+    List<Member> members(ReportRequestDTO request) {
+        return post("regular/member-summary", filter(request), request.getHeaders(),
+                new ParameterizedTypeReference<Response<Member>>() {});
+    }
+
+    private Filter filter(ReportRequestDTO request) {
+        var params = request.getParameters();
+        return new Filter(params.get("P_VA_CODE"), params.get("P_FROM_DATE"), params.get("P_TO_DATE"));
+    }
+
+    private <T> List<T> post(String path, Object body, Map<String, String> source,
+                              ParameterizedTypeReference<Response<T>> type) {
+        HttpHeaders headers = new HttpHeaders();
+        RegularVaTemplate.forward(source).forEach(headers::set);
+        headers.setContentType(MediaType.APPLICATION_JSON);
+        headers.setAccept(List.of(MediaType.APPLICATION_JSON));
+        try {
+            var result = http.exchange(url + path, HttpMethod.POST, new HttpEntity<>(body, headers), type);
+            var response = result.getBody();
+            if (result.getStatusCode().is2xxSuccessful() && response != null && "SUCCESS".equals(response.status())
+                    && response.data() != null) return List.copyOf(response.data());
+        } catch (RestClientException e) {
+            // Do not propagate response bodies or request headers to report status and notifications.
+            throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA data unavailable");
+        }
+        throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA data request rejected");
+    }
+}
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaHistoryReport.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaHistoryReport.java
index c4f612d..421fd2d 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaHistoryReport.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaHistoryReport.java
@@ -1,16 +1,12 @@
 package com.ocbc.ms.report.service.id;
 
-import com.fasterxml.jackson.core.type.TypeReference;
-import com.fasterxml.jackson.databind.ObjectMapper;
 import com.ocbc.ms.report.model.dto.ReportRequestDTO;
 import com.ocbc.ms.report.model.dto.ReportResultDTO;
 import com.ocbc.ms.report.model.enums.ReportStatus;
-import com.ocbc.ms.report.service.id.generate_report.GenerateReportThymeleafService;
 import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
 import com.opencsv.CSVWriter;
 import lombok.RequiredArgsConstructor;
 import org.springframework.stereotype.Service;
-import org.thymeleaf.context.Context;
 
 import java.io.IOException;
 import java.io.StringWriter;
@@ -19,74 +15,130 @@ import java.math.BigDecimal;
 import java.nio.charset.StandardCharsets;
 import java.text.DecimalFormat;
 import java.text.DecimalFormatSymbols;
-import java.time.LocalDate;
-import java.time.ZonedDateTime;
-import java.time.ZoneId;
+import java.time.*;
 import java.time.format.DateTimeFormatter;
-import java.util.List;
-import java.util.Locale;
-import java.util.Objects;
+import java.util.*;
 
 @Service
 @RequiredArgsConstructor
 public class RegularVaHistoryReport {
-    public static final String PDF_TEMPLATE = "ADMRPTC010_PDF";
-    private static final List<String> HEADERS = List.of("Transaction Date", "Channel", "Transaction Type",
+    static final List<String> HISTORY = List.of("Transaction Date", "Channel", "Transaction Type",
             "VA Number", "Member Name", "Remark 1", "Remark 2", "Remark 3", "Amount");
+    static final List<String> MEMBERS = List.of("Company Code", "#", "Member Code", "Member Name", "Period",
+            "Amount", "Last Upload Date", "Last Upload Time", "Customer Type");
+    static final ZoneId JAKARTA = ZoneId.of("Asia/Jakarta");
     private static final DateTimeFormatter DATE = DateTimeFormatter.ofPattern("dd MMM yyyy", Locale.ENGLISH);
-    private static final DateTimeFormatter PRINTED = DateTimeFormatter.ofPattern("dd-MMM-yyyy hh:mm:ss a", Locale.ENGLISH);
+    private static final DateTimeFormatter TIME = DateTimeFormatter.ofPattern("HH:mm:ss");
     private final RequestSynchronizationManager caller;
-    private final GenerateReportThymeleafService renderer;
+    private final RegularVaClient client;
 
-    private final ObjectMapper mapper;
+    public record Row(String date, String channel, String transactionType, String vaNumber, String memberName,
+                      String remark1, String remark2, String remark3, BigDecimal amount) {}
 
-    public ReportResultDTO render(ReportRequestDTO request, boolean pdf) {
-        if (!(request.getData() instanceof List<?>)) {
-            throw new IllegalArgumentException("Regular VA payment rows are required");
+    public ReportResultDTO render(ReportRequestDTO request, RegularVaTemplate template) {
+        if (RegularVaTemplate.find(request.getTemplateKey()) != template || request.getData() != null) {
+            throw new IllegalArgumentException("Regular VA requires a registered template and server-side data");
         }
-        var rows = mapper.convertValue(request.getData(), new TypeReference<List<Row>>() {});
-        byte[] file = pdf ? pdf(rows, request.getParameters().get("printedBy")) : csv(rows);
-        return ReportResultDTO.builder().id(request.getId()).requestId(request.getId())
+        var params = request.getParameters();
+        ZonedDateTime printed = ZonedDateTime.now(JAKARTA);
+        var headers = template.member() ? MEMBERS : HISTORY;
+        var rows = template.member() ? memberRows(client.members(request)) : historyRows(client.history(request));
+        byte[] file = template.pdf ? RegularVaPdf.create(headers, rows, template.member(), params.get("printedBy"), printed)
+                : csv(headers, rows, template.member());
+        String name = printed.format(DateTimeFormatter.ofPattern("ddMMuuuu")) + "_" + params.get("P_VA_CODE")
+                + "_Regular_Virtual_Account_" + (template.member() ? "Member_Summary_" : "Transaction_History_")
+                + printed.format(DateTimeFormatter.ofPattern("ddMMuuuuHHmmss")) + (template.pdf ? ".pdf" : ".csv");
+        var result = ReportResultDTO.builder().id(request.getId()).requestId(request.getId()).fileName(name)
                 .status(ReportStatus.SUCCESS).result(file).build();
+        result.getResultDetails().put(RegularVaTemplate.FILE_NAME, name);
+        return result;
     }
 
-    public record Row(String date, String channel, String transactionType, String vaNumber, String memberName,
-                      String remark1, String remark2, String remark3, BigDecimal amount) {
-        List<String> cells(DecimalFormat money) {
-            return List.of(DATE.format(LocalDate.parse(date)), text(channel), text(transactionType), text(vaNumber),
-                    text(memberName), text(remark1), text(remark2), text(remark3), amount == null ? "" : money.format(amount));
+    private static String text(String value) {
+        return Objects.toString(value, "");
+    }
+
+    private static DecimalFormat money() {
+        return new DecimalFormat("#,##0.00", DecimalFormatSymbols.getInstance(Locale.ENGLISH));
+    }
+
+    static List<List<String>> historyRows(List<Row> data) {
+        var money = money();
+        return data.stream().map(row -> List.of(dateTime(row.date(), true)[0], text(row.channel()),
+                text(row.transactionType()), text(row.vaNumber()), text(row.memberName()), text(row.remark1()),
+                text(row.remark2()), text(row.remark3()), row.amount() == null ? "" : money.format(row.amount()))).toList();
+    }
+
+    static List<List<String>> memberRows(List<RegularVaClient.Member> data) {
+        var money = money();
+        List<List<String>> rows = new ArrayList<>(data.size());
+        for (var member : data) {
+            var uploaded = dateTime(member.submitted(), false);
+            rows.add(List.of(member.company(), Integer.toString(rows.size() + 1), member.memberCode(),
+                    text(member.memberName()), text(member.period()), member.amount() == null ? "" : money.format(member.amount()),
+                    uploaded[0], uploaded[1], text(member.customerType())));
         }
-        private static String text(String value) { return Objects.toString(value, ""); }
+        return rows;
     }
 
-    private List<List<String>> rows(List<Row> data) {
-        DecimalFormat money = new DecimalFormat("#,##0.00", DecimalFormatSymbols.getInstance(Locale.ENGLISH));
-        return data.stream().map(row -> row.cells(money)).toList();
+    static String[] dateTime(String raw, boolean required) {
+        String value = text(raw).strip();
+        if (!value.isEmpty()) {
+            String iso = value.replace(' ', 'T');
+            try {
+                var timestamp = OffsetDateTime.parse(iso).atZoneSameInstant(JAKARTA);
+                return new String[]{DATE.format(timestamp), TIME.format(timestamp)};
+            } catch (DateTimeException ignored) {
+                // DDVDBT also supplies local timestamps without an offset.
+            }
+            for (var format : List.of(DateTimeFormatter.ISO_LOCAL_DATE_TIME,
+                    DateTimeFormatter.ofPattern("uuuuMMddHHmmss"), DateTimeFormatter.ofPattern("dd-MM-uuuu HH:mm:ss"),
+                    DateTimeFormatter.ofPattern("uuuu-MM-dd-HH.mm.ss[.SSSSSS]"))) {
+                try {
+                    var timestamp = LocalDateTime.parse(format == DateTimeFormatter.ISO_LOCAL_DATE_TIME ? iso : value, format);
+                    return new String[]{DATE.format(timestamp), TIME.format(timestamp)};
+                } catch (DateTimeException ignored) {
+                    // Try the next supported provider representation.
+                }
+            }
+            if (!required && value.matches("[0-9]{2}:?[0-9]{2}:?[0-9]{2}")) {
+                try {
+                    return new String[]{"", TIME.format(LocalTime.parse(value.replace(":", ""),
+                            DateTimeFormatter.ofPattern("HHmmss")))};
+                } catch (DateTimeException ignored) {
+                    return new String[]{"", ""};
+                }
+            }
+            try {
+                return new String[]{DATE.format(LocalDate.parse(value)), ""};
+            } catch (DateTimeException ignored) {
+                // An unknown value cannot be used as the transaction date.
+            }
+        }
+        if (required) throw new IllegalArgumentException("Invalid VA transaction date");
+        return new String[]{"", ""};
     }
 
+    // Retain the internal history rendering API. Customer downloads always load their own data.
     public byte[] pdf(List<Row> data) {
-        return pdf(data, caller.getLoginId());
+        return RegularVaPdf.create(HISTORY, historyRows(data), false, caller.getLoginId(), ZonedDateTime.now(JAKARTA));
     }
 
-    private byte[] pdf(List<Row> data, String printedBy) {
-        Context view = new Context();
-        view.setVariable("headers", HEADERS);
-        view.setVariable("rows", rows(data));
-        view.setVariable("printedBy", printedBy);
-        view.setVariable("printedOn", PRINTED.format(ZonedDateTime.now(ZoneId.of("Asia/Jakarta"))));
-        return renderer.generateReportPDF(view, PDF_TEMPLATE);
+    public byte[] csv(List<Row> data) {
+        return csv(HISTORY, historyRows(data), false);
     }
 
-    public byte[] csv(List<Row> data) {
+    static byte[] csv(List<String> headers, List<List<String>> rows, boolean members) {
         StringWriter output = new StringWriter();
         try (CSVWriter writer = new CSVWriter(output, CSVWriter.DEFAULT_SEPARATOR, CSVWriter.DEFAULT_QUOTE_CHARACTER,
                 CSVWriter.DEFAULT_ESCAPE_CHARACTER, "\r\n")) {
             writer.writeNext(new String[]{""});
-            writer.writeNext(HEADERS.toArray(String[]::new));
-            for (List<String> row : rows(data)) {
+            writer.writeNext(headers.toArray(String[]::new));
+            for (List<String> row : rows) {
                 String[] cells = row.toArray(String[]::new);
-                for (int i = 0; i < cells.length - 1; i++) {
-                    if (cells[i].stripLeading().matches("(?s)^[=+@-].*")) cells[i] = "'" + cells[i];
+                for (int i = 0; i < cells.length; i++) {
+                    if (i == (members ? 5 : 8)) continue;
+                    if (members && i == 2 || cells[i].stripLeading().matches("(?s)^[=+@-].*")) cells[i] = "'" + cells[i];
                 }
                 writer.writeNext(cells);
             }
@@ -95,4 +147,4 @@ public class RegularVaHistoryReport {
         }
         return output.toString().getBytes(StandardCharsets.UTF_8);
     }
-}
\ No newline at end of file
+}
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaPdf.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaPdf.java
new file mode 100644
index 0000000..b299b26
--- /dev/null
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaPdf.java
@@ -0,0 +1,108 @@
+package com.ocbc.ms.report.service.id;
+
+import com.itextpdf.io.font.constants.StandardFonts;
+import com.itextpdf.io.image.ImageDataFactory;
+import com.itextpdf.kernel.colors.ColorConstants;
+import com.itextpdf.kernel.colors.DeviceGray;
+import com.itextpdf.kernel.font.PdfFont;
+import com.itextpdf.kernel.font.PdfFontFactory;
+import com.itextpdf.kernel.geom.PageSize;
+import com.itextpdf.kernel.geom.Rectangle;
+import com.itextpdf.kernel.pdf.PdfDocument;
+import com.itextpdf.kernel.pdf.PdfWriter;
+import com.itextpdf.kernel.pdf.canvas.PdfCanvas;
+import com.itextpdf.layout.Document;
+import com.itextpdf.layout.borders.Border;
+import com.itextpdf.layout.borders.SolidBorder;
+import com.itextpdf.layout.element.Cell;
+import com.itextpdf.layout.element.Paragraph;
+import com.itextpdf.layout.element.Table;
+import com.itextpdf.layout.properties.TextAlignment;
+import com.itextpdf.layout.properties.UnitValue;
+import com.itextpdf.layout.properties.VerticalAlignment;
+import org.springframework.core.io.ClassPathResource;
+
+import java.io.ByteArrayOutputStream;
+import java.io.IOException;
+import java.io.UncheckedIOException;
+import java.time.ZonedDateTime;
+import java.time.format.DateTimeFormatter;
+import java.util.List;
+import java.util.Locale;
+
+final class RegularVaPdf {
+    private static final DateTimeFormatter PRINTED = DateTimeFormatter.ofPattern("dd-MMM-yyyy hh:mm:ss a", Locale.ENGLISH);
+
+    private RegularVaPdf() {}
+
+    static byte[] create(List<String> headers, List<List<String>> rows, boolean members, String user, ZonedDateTime now) {
+        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
+        var size = PageSize.A4.rotate();
+        try (var logoFile = new ClassPathResource("ocbc_main_logo.png").getInputStream();
+             var pdf = new PdfDocument(new PdfWriter(bytes));
+             var document = new Document(pdf, size, false)) {
+            var logo = ImageDataFactory.create(logoFile.readAllBytes());
+            var bold = PdfFontFactory.createFont(StandardFonts.HELVETICA_BOLD);
+            var footer = PdfFontFactory.createFont(StandardFonts.HELVETICA_BOLDOBLIQUE);
+            document.setMargins(88, 36, 100, 36);
+            document.setFont(PdfFontFactory.createFont(StandardFonts.HELVETICA));
+            float[] widths = members ? new float[]{120, 30, 80, 90, 90, 90, 90, 90, 90}
+                    : new float[]{55, 95, 80, 90, 90, 90, 90, 90, 90};
+            Table table = new Table(UnitValue.createPercentArray(widths)).useAllAvailableWidth().setFixedLayout();
+            table.setBorder(new SolidBorder(0.7f));
+            for (String header : headers) {
+                table.addHeaderCell(cell(header, 31).setFont(bold).setFontColor(ColorConstants.WHITE)
+                        .setBackgroundColor(ColorConstants.RED).setTextAlignment(TextAlignment.CENTER)
+                        .setBorderBottom(new SolidBorder(ColorConstants.BLACK, 0.7f)));
+            }
+            for (int index = 0; index < rows.size(); index++) {
+                List<String> row = rows.get(index);
+                for (int col = 0; col < row.size(); col++) {
+                    Cell cell = cell(row.get(col), 37);
+                    if (index % 2 == 1) cell.setBackgroundColor(new DeviceGray(0.8f));
+                    if (members && col == 1) cell.setTextAlignment(TextAlignment.CENTER);
+                    if (!members && col == 8) cell.setTextAlignment(TextAlignment.RIGHT);
+                    table.addCell(cell);
+                }
+            }
+            // iText suppresses empty header-only tables. Keep the template even for zero results.
+            if (rows.isEmpty()) table.addCell(new Cell(1, headers.size()).setBorder(Border.NO_BORDER).setPadding(0));
+            document.add(table);
+            String title = "VIRTUAL ACCOUNT " + (members ? "MEMBER" : "TRANSACTION") + " SUMMARY REPORT";
+            pdf.getDocumentInfo().setTitle(title);
+            int pages = pdf.getNumberOfPages();
+            for (int i = 1; i <= pages; i++) {
+                var page = pdf.getPage(i);
+                var canvas = new PdfCanvas(page.newContentStreamAfter(), page.getResources(), pdf);
+                canvas.addImageFittedIntoRectangle(logo, new Rectangle(36, size.getHeight() - 73, 118, 32), false);
+                center(canvas, bold, title, size.getHeight() - 57, size.getWidth());
+                if (members) center(canvas, bold, "as of " + now.toLocalDate(), size.getHeight() - 77, size.getWidth());
+                canvas.setLineWidth(0.7f).rectangle(36, 55, size.getWidth() - 72, 35).stroke();
+                text(canvas, footer, 8, 47, 79, "Printed By :");
+                text(canvas, footer, 8, 106, 79, user);
+                text(canvas, footer, 8, 47, 64, "Printed On :");
+                text(canvas, footer, 8, 106, 64, PRINTED.format(now));
+                text(canvas, footer, 8, size.getWidth() - 120, 69, i + "     of     " + pages);
+                text(canvas, footer, 8, 36, 43, "This is computer-generated and does not require Bank's signature.");
+                canvas.release();
+            }
+        } catch (IOException e) {
+            throw new UncheckedIOException(e);
+        }
+        return bytes.toByteArray();
+    }
+
+    private static Cell cell(String value, float height) {
+        return new Cell().setMinHeight(height).setPadding(4).setFontSize(8).setVerticalAlignment(VerticalAlignment.MIDDLE)
+                .setBorder(Border.NO_BORDER).setBorderLeft(new SolidBorder(ColorConstants.BLACK, 0.7f))
+                .add(new Paragraph(value).setMargin(0).setMultipliedLeading(1.1f));
+    }
+
+    private static void center(PdfCanvas canvas, PdfFont font, String title, float y, float width) {
+        text(canvas, font, 12, (width - font.getWidth(title, 12)) / 2, y, title);
+    }
+
+    private static void text(PdfCanvas canvas, PdfFont font, float size, float x, float y, String value) {
+        canvas.beginText().setFontAndSize(font, size).moveText(x, y).showText(value).endText();
+    }
+}
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaTemplate.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaTemplate.java
new file mode 100644
index 0000000..b00365f
--- /dev/null
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaTemplate.java
@@ -0,0 +1,114 @@
+package com.ocbc.ms.report.service.id;
+
+import com.ocbc.ms.core.bean.RequestHeader;
+import com.ocbc.ms.core.exception.GenericBadException;
+import com.ocbc.ms.report.model.dto.ReportRequestDTO;
+import com.ocbc.ms.report.model.enums.*;
+import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
+
+import java.util.*;
+
+import static org.springframework.util.StringUtils.hasText;
+
+// V2.00 has two rows per customer code. Resolve the format-specific ID before the template cache lookup.
+public enum RegularVaTemplate {
+    HISTORY_PDF("518e1d2c-7f8c-4e63-bdd5-f3e9d1bc2d27", "ADMRPTC010", true),
+    HISTORY_CSV("09dcf220-c3a7-4fd7-881b-50d686cad35b", "ADMRPTC010", false),
+    MEMBER_PDF("29a03fec-b853-40fc-b9da-0dfafb71d039", "ADMRPTC011", true),
+    MEMBER_CSV("dac598f6-7576-45b0-a689-764eb6a12edd", "ADMRPTC011", false);
+
+    public static final String FILE_ID = "regularVaFileId";
+    public static final String FILE_NAME = "regularVaFileName";
+    public final String id;
+    public final String code;
+    public final boolean pdf;
+
+    RegularVaTemplate(String id, String code, boolean pdf) {
+        this.id = id;
+        this.code = code;
+        this.pdf = pdf;
+    }
+
+    public boolean member() {
+        return code.equals("ADMRPTC011");
+    }
+
+    // Customer template codes and File Repository transaction file types have separate catalogs.
+    public String repositoryType() {
+        return member() ? "ADMRPT011" : "ADMRPT010";
+    }
+
+    public static RegularVaTemplate find(String key) {
+        for (var template : values()) {
+            if (template.id.equalsIgnoreCase(key)) return template;
+        }
+        return null;
+    }
+
+    // Legacy Elixir reports in other countries use the same aliases.
+    public static String customerKey(String key, Map<String, String> headers) {
+        for (var template : values()) {
+            if ((template.code + (template.pdf ? "_PDF" : "_CSV")).equals(key)
+                    && "ID".equals(forward(headers).get(RequestHeader.X_SOURCE_COUNTRY))) return template.id;
+        }
+        return key;
+    }
+
+    public static Map<String, String> forward(Map<String, String> headers) {
+        Map<String, String> result = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
+        Set<String> allowed = Set.of(RequestHeader.X_SOURCE_COUNTRY, RequestHeader.X_SOURCE_ID,
+                RequestHeader.X_SOURCE_DATE_TIME, RequestHeader.X_CORRELATION_ID, RequestHeader.X_ACC_JWT,
+                "x-external-id", "authorization", "accept-language");
+        headers.forEach((key, value) -> {
+            if (allowed.stream().anyMatch(key::equalsIgnoreCase)) result.put(key, value);
+        });
+        return result;
+    }
+
+    public void prepare(ReportRequestDTO request, RequestSynchronizationManager caller, EntitlementClientType client) {
+        if (client == EntitlementClientType.STAFF || request.getTriggerChannel() != ReportTriggerChannel.CFO
+                || caller.getCurrentRequestHeader() == null || !"ID".equals(caller.getCurrentRequestHeader().getSourceCountry())
+                || !hasText(caller.getLoginId()) || !hasText(caller.getCurrentOrgId()) || caller.getCurrentUserUUID() == null) {
+            throw new GenericBadException(ReportErrorCode.NOT_ALLOWED, "Customer VA report access required");
+        }
+        var input = request.getParameters();
+        String company = input == null ? null : input.get("P_VA_CODE");
+        if (company == null || !company.matches("[0-9]{1,19}") || request.getData() != null
+                || member() && (hasText(input.get("P_FROM_DATE")) || hasText(input.get("P_TO_DATE")))) {
+            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Invalid Regular VA report filters");
+        }
+        Map<String, String> filters = new HashMap<>();
+        filters.put("P_VA_CODE", company);
+        if (!member()) {
+            for (String key : List.of("P_FROM_DATE", "P_TO_DATE")) {
+                if (hasText(input.get(key))) filters.put(key, input.get(key));
+            }
+        }
+        filters.put("printedBy", caller.getLoginId());
+        filters.put("vaOrg", caller.getCurrentOrgId());
+        filters.put("vaOwner", caller.getCurrentUserUUID().toString());
+        filters.put("vaCreated", java.time.LocalDate.now(RegularVaHistoryReport.JAKARTA).toString());
+        request.setParameters(filters);
+        if (request.getResultTimeout() != null && request.getResultTimeout() < 1) {
+            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Invalid report timeout");
+        }
+        request.setHeaders(forward(request.getHeaders()));
+        request.setId(UUID.randomUUID());
+        request.setFileUploadRequestDTO(null);
+        request.setTemplateKey(id);
+    }
+
+    public static void checkOwner(ReportRequestDTO request, RequestSynchronizationManager caller) {
+        if (request == null || find(request.getTemplateKey()) == null) return;
+        Map<String, String> filters = request.getParameters();
+        if (filters == null || !hasText(caller.getCurrentOrgId()) || caller.getCurrentUserUUID() == null
+                || !caller.getCurrentOrgId().equals(filters.get("vaOrg"))
+                || !caller.getCurrentUserUUID().toString().equals(filters.get("vaOwner"))) {
+            throw new GenericBadException(ReportErrorCode.NOT_ALLOWED, "Report belongs to another user");
+        }
+        if (!hasText(filters.get("vaCreated")) || java.time.LocalDate.parse(filters.get("vaCreated"))
+                .isBefore(java.time.LocalDate.now(RegularVaHistoryReport.JAKARTA).minusYears(1))) {
+            throw new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND, "Regular VA report expired");
+        }
+    }
+}
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportAsyncService.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportAsyncService.java
index c0205a3..1cf7b5e 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportAsyncService.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportAsyncService.java
@@ -68,6 +68,10 @@ public class GenerateReportAsyncService {
 			log.error("Failed triggering engine reportTemplateDTO: {}, reportEngineDTO: {}, reportResultDTO: {}, engineResult: {}, e: {}", 
 					reportTemplateDTO, reportEngineDTO, reportResultDTO, engineResult, e.getMessage());
 			ReportStatus reportStatus = reportResultDTO.getStatus();
+            if (jobMessageDTO.getReportResultDTO() != null
+                    && jobMessageDTO.getReportResultDTO().getStatus() == ReportStatus.FAILED_FILE_UPLOAD) {
+                reportStatus = ReportStatus.FAILED_FILE_UPLOAD;
+            }
 			reportResultDTO = helper.updateFailedResultAndSendNotification(reportResultDTO, reportStatus, reportTemplateDTO, e);
 			return reportResultDTO;
 		}
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportService.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportService.java
index a131ca1..629512e 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportService.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportService.java
@@ -9,6 +9,7 @@ import com.ocbc.ms.report.model.enums.ReportTriggerType;
 import com.ocbc.ms.report.registry.ReportGeneratorRegistry;
 import com.ocbc.ms.report.service.IReportGenerator;
 import com.ocbc.ms.report.service.ITransactionReportService;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
 import lombok.AllArgsConstructor;
 import lombok.extern.slf4j.Slf4j;
 import org.springframework.stereotype.Component;
@@ -78,7 +79,15 @@ public class GenerateReportService {
         log.debug("Generating using ITransactionReportService, beanName: {}, triggerType: {}", beanName, triggerType);
         ReportResultDTO reportResult = service.generateReport(jobMessageDTO.getReportRequestDTO());
         
-        // Notify waiting thread if this is SYNC or ASYNC_WAIT
+        boolean regularVa = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey()) != null;
+        if (regularVa) {
+            reportResult.setId(jobMessageDTO.getReportResultDTO().getId());
+            if (triggerType == ReportTriggerType.SYNC) return reportResult;
+            if (triggerType == ReportTriggerType.ASYNC_WAIT && helper.deliverRegularVa(reportResult)) return reportResult;
+            jobMessageDTO.setReportResultDTO(reportResult);
+            fileUpload.upload(jobMessageDTO);
+            return reportResult;
+        }
         if (ReportTriggerType.SYNC.equals(triggerType) || ReportTriggerType.ASYNC_WAIT.equals(triggerType)) {
             helper.resultCompleted(reportResult);
         } else if (reportResult.getStatus().equals(ReportStatus.SUCCESS)) {
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportNameService.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportNameService.java
index 32c52f6..54c9075 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportNameService.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportNameService.java
@@ -258,7 +258,12 @@ public class ReportNameService implements IReportNameService {
 				ReportTransactionTypeDTO reportTransactionTypeDTO = reportCombinedResponseDTO.getReportTransactionTypeDTO();
 				if (null != reportTransactionTypeDTO) {
 					String code = reportTransactionTypeDTO.getCode();
-					return !notProdCodes.contains(code) && !allFunctions.contains(code);
+					// VirtualAccount is a category. The customer template entitlement is validated below.
+                    String report = reportCombinedResponseDTO.getReportNameTemplateDTO().getCd();
+                    if ("VirtualAccount".equals(code) && ("ADMRPTC010".equals(report) || "ADMRPTC011".equals(report))) {
+                        return false;
+                    }
+                    return !notProdCodes.contains(code) && !allFunctions.contains(code);
 				}
 				return false;
 			});
diff --git a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportResultQueryService.java b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportResultQueryService.java
index 91c104e..f14db6e 100644
--- a/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportResultQueryService.java
+++ b/ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportResultQueryService.java
@@ -1,6 +1,8 @@
 package com.ocbc.ms.report.service.query;
 
 import java.util.UUID;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
 
 import com.ocbc.ms.report.model.enums.ReportErrorCode;
 import com.ocbc.ms.core.exception.GenericBadException;
@@ -23,19 +25,22 @@ import lombok.AllArgsConstructor;
 public class ReportResultQueryService {
 	private ReportResultConverter entityConverter;
 	private ReportProcessRepository repository;
+    private final RequestSynchronizationManager caller;
 	
 	public ReportResultDTO getByRequestId(UUID requestId) {
 		ReportResult reportResult = 
 			repository.findByRequestIdAndStatusCode(requestId, StatusCode.ACTIVE).orElseThrow(() ->
 					new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND,"Report Result not found, requestId=" + requestId)
 	);
-		return entityConverter.convert(reportResult);
+		RegularVaTemplate.checkOwner(reportResult.getReportJobRequest(), caller);
+        return entityConverter.convert(reportResult);
 	}
 	
 	public ReportResultDTO getByResultId(UUID id) {
 		ReportResult reportResult = 
 			repository.findByIdAndStatusCode(id, StatusCode.ACTIVE).orElseThrow(() ->
 					new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND,"Report Result not found, requestId=" + id));
-		return entityConverter.convert(reportResult);
+		RegularVaTemplate.checkOwner(reportResult.getReportJobRequest(), caller);
+        return entityConverter.convert(reportResult);
 	}
 }
diff --git a/ms-report/ms-report-core/src/test/java/com/ocbc/ms/report/core/adapter/elixir/RegularVaFileUploadTest.java b/ms-report/ms-report-core/src/test/java/com/ocbc/ms/report/core/adapter/elixir/RegularVaFileUploadTest.java
new file mode 100644
index 0000000..3899a54
--- /dev/null
+++ b/ms-report/ms-report-core/src/test/java/com/ocbc/ms/report/core/adapter/elixir/RegularVaFileUploadTest.java
@@ -0,0 +1,93 @@
+package com.ocbc.ms.report.core.adapter.elixir;
+
+import com.ocbc.ms.core.exception.GenericBadException;
+import com.ocbc.ms.filerepository.model.dto.FileDTO;
+import com.ocbc.ms.filerepository.model.dto.request.UploadRequestDTO;
+import com.ocbc.ms.report.core.config.ReportConfiguration;
+import com.ocbc.ms.report.core.property.ReportProperty;
+import com.ocbc.ms.report.core.utils.ReportServiceHelper;
+import com.ocbc.ms.report.model.dto.*;
+import com.ocbc.ms.report.model.enums.ReportStatus;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import org.junit.jupiter.api.Test;
+import org.springframework.http.*;
+import org.springframework.util.MultiValueMap;
+import org.springframework.web.client.RestTemplate;
+
+import java.util.HashMap;
+import java.util.UUID;
+
+import static java.nio.charset.StandardCharsets.UTF_8;
+import static org.junit.jupiter.api.Assertions.*;
+import static org.mockito.Mockito.*;
+
+class RegularVaFileUploadTest {
+    private static final String URL = "http://repository/v2/files";
+    private final RestTemplate http = mock(RestTemplate.class);
+    private final ReportConfiguration config = new ReportConfiguration();
+    private final UUID fileId = UUID.randomUUID();
+
+    private ReportServiceFileUpload uploader() {
+        var properties = new ReportProperty();
+        properties.getFileUpload().setRemoteUploadUrl(URL);
+        return new ReportServiceFileUpload(properties, config.reportObjectMapper(), config.reportModelMapper(),
+                http, new ReportServiceHelper());
+    }
+
+    private JobMessageDTO job(RegularVaTemplate template) {
+        var file = new FileDTO();
+        file.setDetail(new HashMap<>());
+        file.getDetail().put("reportName", template.member() ? "Regular Virtual Account Member Summary"
+                : "Regular Virtual Account Transaction History");
+        var upload = new UploadRequestDTO();
+        upload.setFile(file);
+        upload.setStorePolicyName("DEFAULT_ID_S3");
+        upload.setMimeType(template.pdf ? "application/pdf" : "text/csv");
+        var settings = ReportTemplateSettingDTO.builder().fileUploadRequestDTO(upload).build();
+        return JobMessageDTO.builder()
+                .reportTemplateDTO(ReportTemplateDTO.builder().settings(settings).build())
+                .reportRequestDTO(ReportRequestDTO.builder().templateKey(template.id).build())
+                .reportResultDTO(ReportResultDTO.builder().fileName(template.pdf ? "report.pdf" : "report.csv")
+                        .result(new byte[]{1, 2}).status(ReportStatus.SUCCESS).build())
+                .build();
+    }
+
+    private ResponseEntity<byte[]> receipt(String status) {
+        return ResponseEntity.status(HttpStatus.CREATED).body(("{\"file\":{\"id\":\"" + fileId
+                + "\",\"status\":\"" + status + "\"}}").getBytes(UTF_8));
+    }
+
+    @Test
+    void uploadUsesRepositoryCodesAndMultipartContract() {
+        when(http.postForEntity(eq(URL), any(HttpEntity.class), eq(byte[].class))).thenAnswer(call -> {
+            HttpEntity<?> entity = call.getArgument(1);
+            assertEquals(MediaType.MULTIPART_FORM_DATA, entity.getHeaders().getContentType());
+            var parts = (MultiValueMap<?, ?>) entity.getBody();
+            assertTrue(parts.containsKey("inputFile"));
+            assertTrue(parts.containsKey("uploadRequest"));
+            return receipt("UPLOAD_SUCCESS");
+        });
+        for (var template : RegularVaTemplate.values()) {
+            var job = job(template);
+            var uploaded = uploader().upload(job);
+            var detail = uploaded.getFile().getDetail();
+            assertEquals("report", uploaded.getKind());
+            assertEquals("DEFAULT_ID_S3", uploaded.getStorePolicyName());
+            assertEquals("RPT_TYP_TRX", detail.get("transactionType"));
+            assertEquals(template.member() ? "ADMRPT011" : "ADMRPT010", detail.get("fileType"));
+            assertEquals(detail.get("fileType"), detail.get("reportId"));
+            assertEquals(detail.get("fileType"), detail.get("reportCode"));
+            assertEquals(template.pdf ? "pdf" : "csv", detail.get("fileFormat"));
+            assertEquals(fileId.toString(), job.getReportResultDTO().getResultDetails().get(RegularVaTemplate.FILE_ID));
+        }
+    }
+
+    @Test
+    void createdResponseWithFailedStorageNeverPublishesAnId() {
+        var job = job(RegularVaTemplate.MEMBER_CSV);
+        when(http.postForEntity(eq(URL), any(HttpEntity.class), eq(byte[].class))).thenReturn(receipt("UPLOAD_FAILED"));
+        assertThrows(GenericBadException.class, () -> uploader().upload(job));
+        assertEquals(ReportStatus.FAILED_FILE_UPLOAD, job.getReportResultDTO().getStatus());
+        assertFalse(job.getReportResultDTO().getResultDetails().containsKey(RegularVaTemplate.FILE_ID));
+    }
+}
diff --git a/ms-report/ms-report-model/src/main/java/com/ocbc/ms/report/model/dto/ReportRequestDTO.java b/ms-report/ms-report-model/src/main/java/com/ocbc/ms/report/model/dto/ReportRequestDTO.java
index 70d541a..e2c0f6e 100644
--- a/ms-report/ms-report-model/src/main/java/com/ocbc/ms/report/model/dto/ReportRequestDTO.java
+++ b/ms-report/ms-report-model/src/main/java/com/ocbc/ms/report/model/dto/ReportRequestDTO.java
@@ -41,6 +41,7 @@ public class ReportRequestDTO implements Serializable {
 	private Map<String, String> parameters = new HashMap<>();
 	
 	@Builder.Default
+	@lombok.ToString.Exclude
 	private Map<String, String> headers = new HashMap<>(); // forward to FileRepo
 	
 	private UploadRequestDTO fileUploadRequestDTO; // forward to FileRepo
diff --git a/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/RegularVaExportController.java b/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/RegularVaExportController.java
index 9f3c860..4809bdb 100644
--- a/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/RegularVaExportController.java
+++ b/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/RegularVaExportController.java
@@ -1,7 +1,11 @@
 package com.ocbc.ms.report.websvc.controller;
 
 import com.ocbc.ms.report.service.id.RegularVaHistoryReport;
+import com.ocbc.ms.report.service.id.RegularVaClient;
 import lombok.RequiredArgsConstructor;
+import org.springframework.web.bind.annotation.GetMapping;
+import org.springframework.web.bind.annotation.RequestHeader;
+import java.util.Map;
 import org.springframework.http.CacheControl;
 import org.springframework.http.MediaType;
 import org.springframework.http.ResponseEntity;
@@ -14,17 +18,23 @@ import java.util.List;
 
 @RestController
 @RequiredArgsConstructor
-@RequestMapping("/v1/internal/regular-va-export")
+@RequestMapping("/v1")
 public class RegularVaExportController {
     private final RegularVaHistoryReport renderer;
+    private final RegularVaClient client;
 
-    @PostMapping(value = "/pdf", consumes = MediaType.APPLICATION_JSON_VALUE,
+    @GetMapping("/regular-va/company-code/list")
+    public ResponseEntity<List<RegularVaClient.Company>> companies(@RequestHeader Map<String, String> headers) {
+        return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(client.companies(headers));
+    }
+
+    @PostMapping(value = "/internal/regular-va-export/pdf", consumes = MediaType.APPLICATION_JSON_VALUE,
             produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
     public ResponseEntity<byte[]> pdf(@RequestBody List<RegularVaHistoryReport.Row> rows) {
         return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(renderer.pdf(rows));
     }
 
-    @PostMapping(value = "/csv", consumes = MediaType.APPLICATION_JSON_VALUE,
+    @PostMapping(value = "/internal/regular-va-export/csv", consumes = MediaType.APPLICATION_JSON_VALUE,
             produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
     public ResponseEntity<byte[]> csv(@RequestBody List<RegularVaHistoryReport.Row> rows) {
         return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(renderer.csv(rows));
diff --git a/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/ReportController.java b/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/ReportController.java
index 27d8177..4924bae 100644
--- a/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/ReportController.java
+++ b/ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/ReportController.java
@@ -25,6 +25,9 @@ import com.ocbc.ms.report.model.enums.EntitlementClientType;
 import com.ocbc.ms.report.model.enums.ReportTriggerChannel;
 import com.ocbc.ms.report.model.enums.RequestParameter;
 import com.ocbc.ms.report.service.IReportService;
+import com.ocbc.ms.report.model.enums.ReportStatus;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import com.ocbc.ms.report.service.id.RegularVaClient;
 import com.ocbc.ms.report.service.query.ReportResultQueryService;
 
 import lombok.AllArgsConstructor;
@@ -39,6 +42,13 @@ import lombok.extern.slf4j.Slf4j;
 public class ReportController {
 	private IReportService reportService;
 	private ReportResultQueryService reportQuery;
+    private RegularVaClient vaClient;
+
+    private static void bindCustomerRequest(ReportRequestDTO request, Map<String, String> headers) {
+        request.setTemplateKey(RegularVaTemplate.customerKey(request.getTemplateKey(), headers));
+        request.setHeaders(headers);
+        request.setTriggerChannel(ReportTriggerChannel.CFO);
+    }
     
     @PostMapping(value="/register-async-wait", consumes = MediaType.APPLICATION_JSON_VALUE)
     public ResponseEntity<byte[]> registerAsyncWait(
@@ -46,11 +56,10 @@ public class ReportController {
     		@RequestParam(required = false) String partitionerName,
     		@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers ) {
-		log.debug("registerAsyncWait, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+		log.debug("registerAsyncWait, template: {}", request.getTemplateKey());
 		    	
     	// trigger
-		request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
 		ReportResultDTO result = reportService.registerAsyncWait(request, partitionerName, entitlementClientType);
 
     	// return
@@ -64,11 +73,10 @@ public class ReportController {
     		@RequestParam(required = false) String partitionerName,
     		@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers ) {
-    	log.debug("registerSync, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+    	log.debug("registerSync, template: {}", request.getTemplateKey());
     	
     	// trigger
-    	request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
     	ReportResultDTO result = reportService.registerSync(request, partitionerName, entitlementClientType);
     	
     	// return
@@ -82,15 +90,14 @@ public class ReportController {
 			@RequestParam(required = false) String partitionerName,
 			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers) {
-    	log.debug("registerAsync, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+    	log.debug("registerAsync, template: {}", request.getTemplateKey());
     	
 		//for forward headers
-    	request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
     	return reportService.registerAsync(request, partitionerName, entitlementClientType);
     }
     
-    @GetMapping(value="/report-result/{requestId}", consumes = MediaType.APPLICATION_JSON_VALUE) 
+    @GetMapping("/report-result/{requestId}")
     public ReportResultDTO getReportResult(@NotNull @PathVariable UUID requestId) {
     	log.debug("getReportResult, requestId:{}", requestId);
     	
@@ -99,12 +106,28 @@ public class ReportController {
     	return result;
     }
     
-    @GetMapping(value="/report-result/{requestId}/result", consumes = MediaType.APPLICATION_JSON_VALUE)
-    public ResponseEntity<byte[]> getReportResultContent(@NotNull @PathVariable UUID requestId) {
+    @GetMapping("/report-result/{requestId}/result")
+    public ResponseEntity<byte[]> getReportResultContent(@NotNull @PathVariable UUID requestId,
+            @RequestHeader Map<String, String> headers) {
     	log.debug("getReportResultContent, requestId:{}", requestId);
     	
     	// trigger
     	ReportResultDTO result = reportQuery.getByRequestId(requestId);
+        var job = result.getReportJobRequest();
+        var template = job == null ? null : RegularVaTemplate.find(job.getTemplateKey());
+        if (template != null) {
+            if (result.getStatus() != ReportStatus.SUCCESS) {
+                return ResponseEntity.status(ReportStatus.isFailed(result.getStatus()) ? HttpStatus.CONFLICT : HttpStatus.ACCEPTED)
+                        .header("report-status", result.getStatus().getValue()).build();
+            }
+            String fileId = result.getResultDetails().get(RegularVaTemplate.FILE_ID);
+            if (fileId != null) {
+                // Recheck repository access even when report result storage is enabled.
+                result.setResult(vaClient.download(fileId, template.pdf, headers));
+            } else if (result.getResult() == null) {
+                return ResponseEntity.notFound().build();
+            }
+        }
 
     	// return
     	HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
@@ -115,11 +138,10 @@ public class ReportController {
     public ResponseEntity<byte[]> reportProcessing(
             @Valid @RequestBody ReportRequestDTO request,
             @RequestHeader Map<String, String> headers ) {
-        log.debug("reportProcessing, request:{}, headers: {}", request, headers);
+        log.debug("reportProcessing, template: {}", request.getTemplateKey());
 
         // trigger
-        request.setHeaders(headers); // for forward headers
-        request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
         ReportResultDTO result = reportService.generateReport(request);
 
         // return
@@ -133,11 +155,10 @@ public class ReportController {
 			@RequestParam(required = false) String partitionerName,
 			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers ) {
-		log.debug("registerSync, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+		log.debug("registerSync, template: {}", request.getTemplateKey());
 
 		// trigger
-		request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
 		ReportResultDTO result = reportService.generateReportSync(request, partitionerName, entitlementClientType);
 
 		// return
@@ -151,11 +172,10 @@ public class ReportController {
 			@RequestParam(required = false) String partitionerName,
 			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers ) {
-		log.debug("generateReportAsyncWait, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+		log.debug("generateReportAsyncWait, template: {}", request.getTemplateKey());
 
 		// trigger
-		request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
 		ReportResultDTO result = reportService.generateReportAsyncWait(request, partitionerName, entitlementClientType);
 
 		// return
@@ -169,11 +189,10 @@ public class ReportController {
 			@RequestParam(required = false) String partitionerName,
 			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
 			@RequestHeader Map<String, String> headers) {
-		log.debug("registerAsync, request:{}, partitionerName: {}, headers: {}", request, partitionerName, headers);
+		log.debug("registerAsync, template: {}", request.getTemplateKey());
 
 		//for forward headers
-		request.setHeaders(headers); // for forward headers
-		request.setTriggerChannel(ReportTriggerChannel.CFO);
+        bindCustomerRequest(request, headers);
 		return reportService.generateReportAsync(request, partitionerName, entitlementClientType);
 	}
 }
diff --git a/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/service/id/RegularVaReportTest.java b/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/service/id/RegularVaReportTest.java
new file mode 100644
index 0000000..0052296
--- /dev/null
+++ b/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/service/id/RegularVaReportTest.java
@@ -0,0 +1,99 @@
+package com.ocbc.ms.report.service.id;
+
+import com.itextpdf.kernel.pdf.PdfDocument;
+import com.itextpdf.kernel.pdf.PdfReader;
+import com.itextpdf.kernel.pdf.canvas.parser.PdfTextExtractor;
+import com.ocbc.ms.core.exception.GenericBadException;
+import com.ocbc.ms.report.core.utils.ReportServiceHelper;
+import com.ocbc.ms.report.model.dto.ReportRequestDTO;
+import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
+import org.junit.jupiter.api.Test;
+import org.springframework.http.MediaType;
+
+import java.io.ByteArrayInputStream;
+import java.io.IOException;
+import java.math.BigDecimal;
+import java.util.*;
+
+import static java.nio.charset.StandardCharsets.UTF_8;
+import static org.junit.jupiter.api.Assertions.*;
+import static org.mockito.Mockito.*;
+
+class RegularVaReportTest {
+    private final RegularVaClient client = mock(RegularVaClient.class);
+    private final RequestSynchronizationManager caller = mock(RequestSynchronizationManager.class);
+    private final RegularVaHistoryReport renderer = new RegularVaHistoryReport(caller, client);
+    private final RegularVaClient.Member member = new RegularVaClient.Member("8888 - Example", "001234567890",
+            "Member", "July", new BigDecimal("12345.00"), "2024-07-02 19:14:52", "NON AUTO DEBIT");
+
+    private ReportRequestDTO request(RegularVaTemplate template) {
+        return ReportRequestDTO.builder().templateKey(template.id)
+                .parameters(Map.of("P_VA_CODE", "8888", "printedBy", "MAKER")).build();
+    }
+
+    @Test
+    void formatAliasesAreScopedToIndonesia() {
+        String alias = "ADMRPTC010_PDF";
+        assertEquals(RegularVaTemplate.HISTORY_PDF.id, RegularVaTemplate.customerKey(alias, Map.of("X-Source-Country", "ID")));
+        assertEquals(alias, RegularVaTemplate.customerKey(alias, Map.of("X-Source-Country", "SG")));
+        assertNull(RegularVaTemplate.find(alias));
+    }
+
+    @Test
+    void csvHeadersAmountsAndLeadingZerosMatchTemplate() {
+        var input = request(RegularVaTemplate.MEMBER_CSV);
+        when(client.members(input)).thenReturn(List.of(member));
+        var result = renderer.render(input, RegularVaTemplate.MEMBER_CSV);
+        assertEquals("\"\"\r\n\"Company Code\",\"#\",\"Member Code\",\"Member Name\",\"Period\",\"Amount\","
+                + "\"Last Upload Date\",\"Last Upload Time\",\"Customer Type\"\r\n"
+                + "\"8888 - Example\",\"1\",\"'001234567890\",\"Member\",\"July\",\"12,345.00\","
+                + "\"02 Jul 2024\",\"19:14:52\",\"NON AUTO DEBIT\"\r\n", new String(result.getResult(), UTF_8));
+        var headers = ReportServiceHelper.buildHeaderValue(result);
+        assertEquals(result.getFileName(), headers.getContentDisposition().getFilename());
+        assertEquals("csv", headers.getContentType().getSubtype());
+    }
+
+    @Test
+    void historyCsvEscapesTextAndSkipsClientSuppliedRows() {
+        var input = request(RegularVaTemplate.HISTORY_CSV);
+        var row = new RegularVaHistoryReport.Row("2026-09-14", "ATM TRANSACTION", "14 - Transfer Masuk",
+                "VA8888001234567890", "=1+1", "A, B", null, null, BigDecimal.TEN);
+        when(client.history(input)).thenReturn(List.of(row));
+        var result = renderer.render(input, RegularVaTemplate.HISTORY_CSV);
+        String csv = new String(result.getResult(), UTF_8);
+        assertTrue(csv.startsWith("\"\"\r\n\"Transaction Date\",\"Channel\",\"Transaction Type\""));
+        assertTrue(csv.endsWith("\"14 Sep 2026\",\"ATM TRANSACTION\",\"14 - Transfer Masuk\","
+                + "\"VA8888001234567890\",\"'=1+1\",\"A, B\",\"\",\"\",\"10.00\"\r\n"));
+        input.setData(List.of(row));
+        assertThrows(IllegalArgumentException.class, () -> renderer.render(input, RegularVaTemplate.HISTORY_CSV));
+        verify(client, times(1)).history(input);
+    }
+
+    @Test
+    void paginatedAndEmptyPdfsKeepHeadersAndFooter() throws IOException {
+        for (var template : List.of(RegularVaTemplate.MEMBER_PDF, RegularVaTemplate.HISTORY_PDF)) {
+            var input = request(template);
+            if (template.member()) when(client.members(input)).thenReturn(Collections.nCopies(21, member));
+            else when(client.history(input)).thenReturn(List.of());
+            var result = renderer.render(input, template);
+            assertEquals(MediaType.APPLICATION_PDF, ReportServiceHelper.buildHeaderValue(result).getContentType());
+            try (var pdf = new PdfDocument(new PdfReader(new ByteArrayInputStream(result.getResult())))) {
+                assertEquals(template.member() ? 3 : 1, pdf.getNumberOfPages());
+                for (int page = 1; page <= pdf.getNumberOfPages(); page++) {
+                    var text = PdfTextExtractor.getTextFromPage(pdf.getPage(page));
+                    assertTrue(text.contains("SUMMARY REPORT"));
+                    assertTrue(text.contains("MAKER"));
+                    assertTrue(text.contains(template.member() ? "Member Code" : "Channel"));
+                }
+            }
+        }
+    }
+
+    @Test
+    void rejectsRetrievalByAnotherOrganization() {
+        var input = request(RegularVaTemplate.MEMBER_CSV);
+        input.setParameters(Map.of("vaOrg", "ORG", "vaOwner", "user"));
+        when(caller.getCurrentOrgId()).thenReturn("OTHER");
+        assertThrows(GenericBadException.class, () -> RegularVaTemplate.checkOwner(input, caller));
+    }
+}
diff --git a/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/websvc/controller/ReportControllerTest.java b/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/websvc/controller/ReportControllerTest.java
index 6b22679..0e9d3b9 100644
--- a/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/websvc/controller/ReportControllerTest.java
+++ b/ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/websvc/controller/ReportControllerTest.java
@@ -6,6 +6,9 @@ import java.io.IOException;
 import java.time.OffsetDateTime;
 import java.util.HashMap;
 import java.util.UUID;
+import com.ocbc.ms.report.service.id.RegularVaClient;
+import com.ocbc.ms.report.service.id.RegularVaTemplate;
+import static org.junit.jupiter.api.Assertions.assertArrayEquals;
 
 import org.junit.jupiter.api.BeforeEach;
 import org.junit.jupiter.api.Test;
@@ -29,6 +32,7 @@ class ReportControllerTest {
 	
 	@Mock private ReportService reportService;
 	@Mock private ReportResultQueryService reportQuery;
+    @Mock private RegularVaClient vaClient;
 	
 	private ReportResultDTO reportResultVO;
 
@@ -94,6 +98,20 @@ class ReportControllerTest {
 		verify(reportQuery, Mockito.times(1)).getByRequestId(requestId);
 	}
 	
+    @Test
+    void asyncMemberReportDownloadsUsingRepositoryReceipt() {
+        String fileId = UUID.randomUUID().toString();
+        var id = reportResultVO.getRequestId();
+        var headers = new HashMap<String, String>();
+        reportResultVO.setReportJobRequest(ReportRequestDTO.builder().templateKey(RegularVaTemplate.MEMBER_PDF.id).build());
+        reportResultVO.setResult(new byte[]{0}); // An archived report still requires a repository access check.
+        reportResultVO.getResultDetails().put(RegularVaTemplate.FILE_ID, fileId);
+        Mockito.when(reportQuery.getByRequestId(id)).thenReturn(reportResultVO);
+        byte[] file = new byte[]{37, 80, 68, 70};
+        Mockito.when(vaClient.download(fileId, true, headers)).thenReturn(file);
+        assertArrayEquals(file, controller.getReportResultContent(id, headers).getBody());
+    }
+
 	@Test
 	void givenValidRequestId_WhenGetReportResultContent_ThenReturnContent() {
 		// mock
@@ -105,7 +123,7 @@ class ReportControllerTest {
 			.thenReturn(reportResultVO);
 		
 		// test
-		controller.getReportResultContent(requestId);
+		controller.getReportResultContent(requestId, new HashMap<>());
 		verify(reportQuery, Mockito.times(1)).getByRequestId(requestId);
 	}
 }
diff --git a/ms-virtual-account-corp/config/db/migration/id/V1.20__mva_member_confirmation.sql b/ms-virtual-account-corp/config/db/migration/id/V1.20__mva_member_confirmation.sql
new file mode 100644
index 0000000..0e35420
--- /dev/null
+++ b/ms-virtual-account-corp/config/db/migration/id/V1.20__mva_member_confirmation.sql
@@ -0,0 +1,26 @@
+-- Only provider-acknowledged changes while DDVDBT catches up. Never read upload drafts as members.
+CREATE TABLE virtual_account_detail_corp_id.mva_member_confirmation (
+    org_id text NOT NULL,
+    cif text NOT NULL,
+    company text NOT NULL,
+    contract_no uuid NOT NULL,
+    master_account text NOT NULL,
+    member_code text NOT NULL,
+    revision uuid NOT NULL UNIQUE,
+    action char(1) NOT NULL CHECK (action IN ('A','D')),
+    member_name text,
+    period text,
+    amount numeric,
+    submitted text,
+    confirmed_at timestamptz NOT NULL DEFAULT clock_timestamp(),
+    PRIMARY KEY (org_id, cif, company, contract_no, master_account, member_code)
+);
+CREATE INDEX mva_confirmation_expiry ON virtual_account_detail_corp_id.mva_member_confirmation (confirmed_at);
+DO $grants$
+BEGIN
+    IF to_regrole('virtual_account_detail_corp_id') IS NOT NULL THEN
+        GRANT SELECT, INSERT, UPDATE, DELETE ON virtual_account_detail_corp_id.mva_member_confirmation
+            TO virtual_account_detail_corp_id;
+    END IF;
+END;
+$grants$;
diff --git a/ms-virtual-account-corp/docs/mva-id.md b/ms-virtual-account-corp/docs/mva-id.md
index defd02c..cd661be 100644
--- a/ms-virtual-account-corp/docs/mva-id.md
+++ b/ms-virtual-account-corp/docs/mva-id.md
@@ -1,6 +1,6 @@
 # Upload Member VA Indonesia
 
-Service ini menerima nomor member yang disediakan perusahaan. Jalur yang aktif hanya controller MemberUploadController untuk negara ID. Jalur SG untuk opening VA, perubahan tunggal, PayNow, laporan dan listener Kafka tidak didaftarkan.
+Service ini menerima nomor member yang disediakan perusahaan. Untuk negara ID, MemberUploadController menangani upload dan RegularReportController menyediakan data laporan. Jalur SG untuk opening VA, perubahan tunggal, PayNow, laporan dan listener Kafka tidak didaftarkan.
 
 ## Kontrak HTTP
 
@@ -15,7 +15,7 @@ Semua endpoint menggunakan POST, header customer yang berlaku dan entitlement MV
 | /v1/mva/action/{actionType} | Satu perintah. DELETE dan SUBMIT awal membutuhkan uploadId dan revision. Untuk aksi selanjutnya kirim transactionRecordGroupId dan transactionVersion terkini. AUTH_REJECT membutuhkan reasonForRejection. AUTH_APPROVE mengikuti kebijakan TAC. |
 | /v1/mva/bulk/{actionType} | Array 1 sampai 50 perintah dengan uploadId berbeda. Periksa data dan errorCode masing-masing. Keberhasilan satu file tidak dibatalkan jika file lain gagal. |
 
-Format sementara menunggu contoh file resmi. Gunakan TXT UTF-8 tanpa header atau ZIP dengan satu TXT di root. Batas input dan hasil ekstraksi masing-masing 1 MiB. Jumlah baris mengikuti va.batch.create.size. Nomor harus unik, 10 hingga 19 digit dan berawalan kode perusahaan. Nominal nonnegatif, tanpa pemisah ribuan, maksimal dua desimal.
+Format sementara menunggu contoh file resmi. Gunakan TXT UTF-8 tanpa header atau ZIP dengan satu TXT di root. Batas input dan hasil ekstraksi masing-masing 1 MiB. Jumlah baris mengikuti va.batch.create.size. Gunakan kode member unik 10 hingga 19 digit, termasuk nol di depan. Kirim kode perusahaan secara terpisah. Nominal nonnegatif, tanpa pemisah ribuan, maksimal dua desimal.
 
     nomor|nama|nominal|deskripsi|A
 
@@ -35,3 +35,19 @@ Kolom akhir opsional dengan default A. Provider memperlakukan A sebagai registra
 - Pastikan mapping workflow CFO untuk MVA dan CREATE, policy MAKER_APPROVER, schema detail, serta routing skip_event_callback sesuai. Service workflow mengambil parameter dari mapping server. Untuk segmen 9, verifikasi aturan Product, InitAcctNo, TxnSrc FILE_UPLOAD dan TxnAmount total nominal pada policy ID. Tidak ada rekening tujuan dalam file ini.
 - Setelah timeout, periksa inquiry dengan uploadId. IN_PROGRESS dapat berarti respons workflow belum pasti atau sebagian member sudah terkirim. Bila proses terhenti saat busy, verifikasi task, versi, audit dan hasil per member dengan bankReference sebelum rekonsiliasi manual. Jangan replay batch. Tidak ada endpoint untuk menghapus lock atau mengubah status final secara sepihak.
 - Konsumen lama perlu berpindah ke kontrak ini. Batch SG yang tidak mempunyai uploadId tidak ditransisikan melalui endpoint baru.
+
+## Data laporan Regular
+
+Terapkan migrasi ID V1.20 sebelum menerima approval baru. Isi binding server dari Virtual Account Setup yang berlaku. Tambahkan companyName untuk label dan customerType hanya bila jenis nasabah berlaku untuk seluruh perusahaan. Nilai customer_type per member dari provider mendapat prioritas.
+
+- POST /v1/mva/report/company-code/list menerima objek kosong dan mengembalikan pasangan code dan label sesuai organisasi, CIF dan rekening yang boleh diakses.
+- POST /v1/mva/report/regular/member-summary menerima {"company":"8888"}. Service membaca /vareguler/getmemberva dan menggabungkan perubahan per member yang telah diakui /vareguler. Respons not-found yang dikenali dianggap daftar kosong. Gangguan provider menggagalkan laporan.
+- POST /v1/mva/report/regular/transaction-history menerima {"company":"8888","fromDate":"2026-09-01","toDate":"2026-09-30"}. Service meneruskan rentang ke /vareguler/getreport. Tanpa tanggal, periode Jakarta adalah T-7 sampai T. Batasnya 90 hari inklusif, dalam satu tahun terakhir.
+
+Contoh baris dengan kode member yang berbeda dari kode perusahaan 8888 berikut dapat dipakai untuk upload TXT.
+
+    001234567890|Member Example|12345.00|September|A
+
+Gunakan alur upload, SUBMIT, dan AUTH_APPROVE sesuai matriks workflow. Periksa kembali inquiry untuk revision, transactionRecordGroupId, transactionVersion dan status terbaru. Draft, penolakan dan write tanpa konfirmasi tidak menambah member ke laporan. Pada batch yang terkirim sebagian, hanya baris dengan respons sukses yang cocok dapat muncul sebelum replikasi DDVDBT selesai.
+
+Tabel mva_member_confirmation menyimpan perubahan terakhir per organisasi, CIF, perusahaan, kontrak, rekening dan kode member. Saat summary dibaca, service menghapus konfirmasi yang sudah tercermin di DDVDBT atau berumur lebih dari 24 jam. Instruksi D yang dikonfirmasi menyembunyikan baris lama selama replikasi. Periksa sinkronisasi DDVDBT jika data belum tersedia setelah jangka itu. Waktu tersebut adalah toleransi replikasi lokal.
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberConfirmations.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberConfirmations.java
new file mode 100644
index 0000000..577bc00
--- /dev/null
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberConfirmations.java
@@ -0,0 +1,110 @@
+package com.ocbc.ms.va.detail.integration.regular;
+
+import com.ocbc.ms.va.detail.form.VirtualAccountDto;
+import com.ocbc.ms.va.detail.integration.regular.RegularApi.Payload;
+import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Member;
+import com.ocbc.ms.va.detail.integration.regular.RegularSettings.Binding;
+import lombok.RequiredArgsConstructor;
+import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
+import org.springframework.jdbc.core.JdbcTemplate;
+import org.springframework.stereotype.Service;
+import org.springframework.transaction.annotation.Propagation;
+import org.springframework.transaction.annotation.Transactional;
+
+import java.time.*;
+import java.util.*;
+
+import static org.springframework.util.StringUtils.hasText;
+
+@Service
+@RequiredArgsConstructor
+@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
+public class MemberConfirmations {
+    private final JdbcTemplate db;
+
+    // A later row may fail after the provider has committed this one.
+    @Transactional(propagation = Propagation.REQUIRES_NEW)
+    public void save(Binding b, Payload response, VirtualAccountDto sent) {
+        db.update("""
+                INSERT INTO virtual_account_detail_corp_id.mva_member_confirmation
+                    (org_id,cif,company,contract_no,master_account,member_code,revision,action,member_name,period,amount,submitted)
+                VALUES (?,?,?,?,?,?,?,?,?,?,?,?)
+                ON CONFLICT (org_id,cif,company,contract_no,master_account,member_code)
+                DO UPDATE SET revision = excluded.revision, action = excluded.action, member_name = excluded.member_name,
+                    period = excluded.period, amount = excluded.amount, submitted = excluded.submitted,
+                    confirmed_at = excluded.confirmed_at
+                """, b.orgId(), b.cif(), b.company(), b.contractNo(), b.masterAccount(), response.number(),
+                UUID.randomUUID(), response.status(), hasText(response.name()) ? response.name() : sent.getAccountName(),
+                response.description() == null ? sent.getBillDescription() : response.description(),
+                response.amount() == null ? sent.getBillAmount() : response.amount(), response.submitted());
+    }
+
+    record Change(UUID revision, boolean deleted, Member member) {}
+
+    List<Member> merge(Binding b, List<Payload> snapshot) {
+        Map<String, Member> members = new LinkedHashMap<>();
+        for (Payload row : snapshot) {
+            if (!"D".equals(row.status())) {
+                members.put(row.number(), new Member(b.label(), row.number(), row.name(), row.description(),
+                        row.amount(), row.submitted(), hasText(row.customerType()) ? row.customerType() : b.customerType()));
+            }
+        }
+        db.update("""
+                DELETE FROM virtual_account_detail_corp_id.mva_member_confirmation
+                WHERE confirmed_at < now() - interval '24 hours'
+                """);
+        var changes = db.query("""
+                SELECT revision, action, member_code, member_name, period, amount, submitted
+                FROM virtual_account_detail_corp_id.mva_member_confirmation
+                WHERE org_id = ? AND cif = ? AND company = ? AND contract_no = ? AND master_account = ?
+                ORDER BY confirmed_at, member_code
+                """, (rs, i) -> new Change(rs.getObject("revision", UUID.class), "D".equals(rs.getString("action")),
+                new Member(b.label(), rs.getString("member_code"), rs.getString("member_name"), rs.getString("period"),
+                        rs.getBigDecimal("amount"), rs.getString("submitted"), b.customerType())),
+                b.orgId(), b.cif(), b.company(), b.contractNo(), b.masterAccount());
+        for (var change : changes) {
+            if (apply(members, change)) {
+                // Compare the revision so a concurrent approval cannot be removed.
+                db.update("DELETE FROM virtual_account_detail_corp_id.mva_member_confirmation WHERE revision = ?",
+                        change.revision());
+            }
+        }
+        return List.copyOf(members.values());
+    }
+
+    static boolean apply(Map<String, Member> members, Change change) {
+        Member updated = change.member();
+        Member current = members.get(updated.memberCode());
+        LocalDateTime incoming = timestamp(updated.submitted());
+        LocalDateTime remote = current == null ? null : timestamp(current.submitted());
+        if (remote != null && incoming != null && remote.isAfter(incoming)) return true;
+        if (change.deleted()) return members.remove(updated.memberCode()) == null;
+        if (current != null && Objects.equals(current.memberName(), updated.memberName())
+                && Objects.equals(current.period(), updated.period()) && current.amount() != null
+                && current.amount().compareTo(updated.amount()) == 0 && hasText(current.submitted())
+                && (!hasText(updated.submitted()) || current.submitted().equals(updated.submitted())
+                    || remote != null && remote.equals(incoming))) {
+            return true;
+        }
+        if (current != null && hasText(current.customerType())) {
+            updated = new Member(updated.company(), updated.memberCode(), updated.memberName(), updated.period(),
+                    updated.amount(), updated.submitted(), current.customerType());
+        }
+        members.put(updated.memberCode(), updated);
+        return false;
+    }
+
+    private static LocalDateTime timestamp(String raw) {
+        if (!hasText(raw)) return null;
+        String value = raw.strip().replace(' ', 'T');
+        try {
+            return OffsetDateTime.parse(value).atZoneSameInstant(ZoneId.of("Asia/Jakarta")).toLocalDateTime();
+        } catch (DateTimeException ignored) {
+            try {
+                return LocalDateTime.parse(value);
+            } catch (DateTimeException unknown) {
+                return null;
+            }
+        }
+    }
+}
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberUploads.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberUploads.java
index 3e5680e..34aa653 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberUploads.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberUploads.java
@@ -164,7 +164,6 @@ public class MemberUploads {
         List<VirtualAccountDto> rows;
         try {
             rows = MemberFile.parse(name, data, limits.getBatchCreateSize());
-            if (rows.stream().anyMatch(r -> !r.getAccountNo().startsWith(company))) throw invalid();
         } catch (BusinessException ex) {
             insert(h, binding, id, name, List.of(), "UPLOAD_FAILED");
             throw ex;
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularApi.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularApi.java
index 692a06e..414a899 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularApi.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularApi.java
@@ -44,6 +44,7 @@ public class RegularApi {
                    @JsonProperty("virtual_account_name") String name, @JsonProperty("bill_amount") BigDecimal amount,
                    @JsonProperty("bill_description") String description, @JsonProperty("status_debitur") String status,
                    @JsonProperty("submit_date") String submitted, String currency,
+                   @JsonProperty("customer_type") String customerType, @JsonProperty("total_rows") Integer total,
                    List<Payload> list, List<Payment> details) {}
 
     @JsonIgnoreProperties(ignoreUnknown = true)
@@ -51,7 +52,9 @@ public class RegularApi {
                    @JsonProperty("va_name") String name, @JsonProperty("account_no") String account,
                    @JsonProperty("reference_number") String reference, @JsonProperty("transaction_date") String date,
                    @JsonProperty("transaction_type") String type, BigDecimal amount,
-                   String remark1, String remark2, String remark3) {}
+                   String remark1, String remark2, String remark3, String channel,
+                   @JsonProperty("transaction_code") String transactionCode,
+                   @JsonProperty("transaction_description") String description) {}
 
     enum Operation {
         INQUIRY("/inquiry", VA_ACCOUNTS_INQUIRE_ERROR),
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularMembers.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularMembers.java
index b6c9cc7..0da7090 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularMembers.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularMembers.java
@@ -29,6 +29,7 @@ public class RegularMembers {
     private final RegularApi api;
     private final RegularSettings settings;
     private final AccountHelper accounts;
+    private final MemberConfirmations confirmations;
 
     Payload inquiry(RequestHeader header, String company, String number) {
         Payload row = api.call(header, INQUIRY, company, Map.of("virtual_account_no", number), null);
@@ -43,7 +44,8 @@ public class RegularMembers {
         if (data == null) {
             return List.of();
         }
-        if (data.list() == null || data.list().stream().anyMatch(row -> row == null
+        if (data.list() == null || (data.total() != null && data.total() != data.list().size())
+                || data.list().stream().anyMatch(row -> row == null
                 || !company.equals(row.company()) || !hasText(row.number()))) {
             throw new BusinessException(VA_ACCOUNTS_RETRIEVE_ERROR);
         }
@@ -60,7 +62,8 @@ public class RegularMembers {
             throw new BusinessException(PARAM_MISSING_ERROR);
         }
         for (var row : rows) {
-            if (row == null || !hasText(row.getAccountNo()) || !seen.add(row.getAccountNo())
+            if (row == null || !hasText(row.getAccountNo()) || !row.getAccountNo().matches("[0-9]{10,19}")
+                    || !seen.add(row.getAccountNo())
                     || (!deleting && (!hasText(row.getAccountName()) || row.getBillAmount() == null
                     || row.getBillAmount().signum() < 0 || !hasText(row.getBillDescription())
                     || row.getEntityType() != EntityType.NORMAL || row.getIndividualDetail() != null
@@ -81,7 +84,7 @@ public class RegularMembers {
         }
         validate(rows, false);
         for (var row : rows) {
-            if (!row.getAccountNo().startsWith(company) || !("A".equals(row.getMemberStatus()) || "D".equals(row.getMemberStatus()))) {
+            if (!("A".equals(row.getMemberStatus()) || "D".equals(row.getMemberStatus()))) {
                 throw new BusinessException(PARAM_VALID_ERROR);
             }
             if ("D".equals(row.getMemberStatus()) && inquiry(header, company, row.getAccountNo()) == null) {
@@ -100,6 +103,7 @@ public class RegularMembers {
                         || !status.equals(result.status())) {
                     throw new UnconfirmedVAOperationException(VA_ACCOUNTS_MANAGE_ERROR);
                 }
+                confirmations.save(binding, result, row);
                 results.add(view(result));
             } catch (RuntimeException ex) {
                 // Some members may already be committed. Never automatically replay the batch.
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReportData.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReportData.java
new file mode 100644
index 0000000..f01def9
--- /dev/null
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReportData.java
@@ -0,0 +1,94 @@
+package com.ocbc.ms.va.detail.integration.regular;
+
+import com.ocbc.ms.core.bean.RequestHeader;
+import com.ocbc.ms.va.detail.exceptions.BusinessException;
+import com.ocbc.ms.va.detail.service.helper.AccountHelper;
+import lombok.RequiredArgsConstructor;
+import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
+import org.springframework.stereotype.Service;
+
+import java.math.BigDecimal;
+import java.time.LocalDate;
+import java.time.ZoneId;
+import java.util.*;
+
+import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
+import static org.springframework.util.StringUtils.hasText;
+
+@Service
+@RequiredArgsConstructor
+@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
+public class RegularReportData {
+    private static final ZoneId JAKARTA = ZoneId.of("Asia/Jakarta");
+    private final RegularSettings settings;
+    private final AccountHelper accounts;
+    private final RegularReports reports;
+    private final RegularMembers members;
+    private final MemberConfirmations confirmations;
+
+    public record Company(String code, String label) {}
+    public record Filter(String company, String fromDate, String toDate) {}
+    public record Member(String company, String memberCode, String memberName, String period,
+                         BigDecimal amount, String submitted, String customerType) {}
+    public record Transaction(String date, String channel, String transactionType, String vaNumber, String memberName,
+                              String remark1, String remark2, String remark3, BigDecimal amount) {}
+
+    public List<Company> companies(RequestHeader header) {
+        var visible = settings.visible(header);
+        var masters = accounts.getMasterAccountList(header,
+                visible.stream().map(RegularSettings.Binding::masterAccount).distinct().toList());
+        if (masters == null) return List.of();
+        Set<String> entitled = new HashSet<>();
+        masters.forEach(account -> entitled.add(account.getAccountNo()));
+        return visible.stream().filter(b -> entitled.contains(b.masterAccount()))
+                .map(b -> new Company(b.company(), b.label())).sorted(Comparator.comparing(Company::code)).toList();
+    }
+
+    public List<Member> summary(RequestHeader header, Filter filter) {
+        var binding = reports.authorized(header, filter.company());
+        if (hasText(filter.fromDate()) || hasText(filter.toDate())) throw new BusinessException(PARAM_VALID_ERROR);
+        return confirmations.merge(binding, members.list(header, binding.company(), null));
+    }
+
+    record Range(LocalDate from, LocalDate to) {}
+
+    static Range range(Filter filter, LocalDate today) {
+        LocalDate from = hasText(filter.fromDate()) ? RegularReports.date(filter.fromDate()) : today.minusDays(7);
+        LocalDate to = hasText(filter.toDate()) ? RegularReports.date(filter.toDate()) : today;
+        if (from.isBefore(today.minusYears(1)) || to.isAfter(today) || to.isBefore(from)
+                || to.isAfter(from.plusDays(89))) throw new BusinessException(PARAM_VALID_ERROR);
+        return new Range(from, to);
+    }
+
+    public List<Transaction> history(RequestHeader header, Filter filter) {
+        var binding = reports.authorized(header, filter.company());
+        Range range = range(filter, LocalDate.now(JAKARTA));
+        return reports.payments(header, binding.company(), range.from(), range.to(), null).stream()
+                .map(row -> transaction(binding.company(), row)).toList();
+    }
+
+    static Transaction transaction(String company, RegularApi.Payment row) {
+        // DDVDET.VATRVAAC already contains the company and member code.
+        String number = row.number().strip();
+        if (!number.startsWith("VA")) number = "VA" + number;
+        if (!number.startsWith("VA" + company) || !number.matches("VA[0-9]+")
+                || number.length() <= company.length() + 2 || !hasText(row.date()) || row.amount() == null) {
+            throw new BusinessException(VA_TRANSACTIONS_LIST_ERROR);
+        }
+        String type = row.transactionCode();
+        if (hasText(row.description())) type = hasText(type) ? type + " - " + row.description() : row.description();
+        // Some providers send VATRCTYP (ISO currency) as transaction_type.
+        if (!hasText(type) && hasText(row.type()) && !currency(row.type())) type = row.type();
+        return new Transaction(row.date(), row.channel(), type, number, row.name(),
+                row.remark1(), row.remark2(), row.remark3(), row.amount());
+    }
+
+    private static boolean currency(String value) {
+        try {
+            Currency.getInstance(value.strip().toUpperCase(Locale.ROOT));
+            return true;
+        } catch (IllegalArgumentException ignored) {
+            return false;
+        }
+    }
+}
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReports.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReports.java
index 499c02b..11ae54f 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReports.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReports.java
@@ -35,7 +35,7 @@ public class RegularReports {
     private final AccountHelper accounts;
     private final RegularApi api;
 
-    private RegularSettings.Binding authorized(RequestHeader header, String company) {
+    RegularSettings.Binding authorized(RequestHeader header, String company) {
         var binding = settings.company(header, company);
         if (!binding.masterAccount().equals(accounts.matchMasterAccountNo(header, RegularClient.masters(binding)))) {
             throw new BusinessException(NO_ACCESS_MVA_ERROR);
@@ -156,6 +156,10 @@ public class RegularReports {
         String company = filter.getCustomerCode();
         LocalDate start = date(filter.getStartDate());
         LocalDate end = date(filter.getEndDate());
+        return payments(header, company, start, end, numbers);
+    }
+
+    List<Payment> payments(RequestHeader header, String company, LocalDate start, LocalDate end, List<String> numbers) {
         if (end.isBefore(start)) {
             throw new BusinessException(PARAM_VALID_ERROR);
         }
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularSettings.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularSettings.java
index d2a568f..bb50eec 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularSettings.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularSettings.java
@@ -24,7 +24,12 @@ public class RegularSettings {
     private List<Binding> bindings = List.of();
 
     // api-subs has no contract discovery endpoint. Never accept these associations from a request.
-    public record Binding(String orgId, String cif, String company, String masterAccount, UUID contractNo) {}
+    public record Binding(String orgId, String cif, String company, String masterAccount, UUID contractNo,
+                          String companyName, String customerType) {
+        public String label() {
+            return hasText(companyName) ? company + " - " + companyName.strip() : company;
+        }
+    }
 
     private void validate() {
         boolean valid;
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/service/workflow/pre/BatchCreateVirtualAccountService.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/service/workflow/pre/BatchCreateVirtualAccountService.java
index e11e143..5244cca 100644
--- a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/service/workflow/pre/BatchCreateVirtualAccountService.java
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/service/workflow/pre/BatchCreateVirtualAccountService.java
@@ -89,11 +89,7 @@ public class BatchCreateVirtualAccountService extends AbstractWorkflowService<Vi
                         || rows.size() > vamsConfig.getBatchCreateSize()) {
                     throw new BusinessException(ErrorCodeEnum.PARAM_VALID_ERROR);
                 }
-                for (var row : rows) {
-                    vamsHelper.checkAccountNo(row.getAccountNo());
-                    vamsHelper.checkVirtualAccountNoListMatchCustomerCode(virtualAccountBatchCreateForm.getCustomerCode(),
-                            List.of(row.getAccountNo()));
-                }
+                // ID uses a debtor code separate from the company. checkParam validates the saved rows.
             } else {
                 validParam(requestHeader, virtualAccountBatchCreateForm, contract);
             }
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/test/java/com/ocbc/ms/va/detail/integration/regular/RegularReportDataTest.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/test/java/com/ocbc/ms/va/detail/integration/regular/RegularReportDataTest.java
new file mode 100644
index 0000000..82fe11b
--- /dev/null
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/test/java/com/ocbc/ms/va/detail/integration/regular/RegularReportDataTest.java
@@ -0,0 +1,102 @@
+package com.ocbc.ms.va.detail.integration.regular;
+
+import com.ocbc.ms.core.bean.RequestHeader;
+import com.ocbc.ms.va.detail.exceptions.BusinessException;
+import com.ocbc.ms.va.detail.exceptions.UnconfirmedVAOperationException;
+import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Filter;
+import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Member;
+import com.ocbc.ms.va.detail.service.helper.AccountHelper;
+import org.junit.jupiter.api.Test;
+
+import java.math.BigDecimal;
+import java.time.LocalDate;
+import java.util.*;
+
+import static com.ocbc.ms.va.detail.enums.TransactionTaskTypeEnum.VA_BATCH_CREATE;
+import static com.ocbc.ms.va.detail.integration.regular.RegularApi.Operation.*;
+import static java.nio.charset.StandardCharsets.UTF_8;
+import static org.junit.jupiter.api.Assertions.*;
+import static org.mockito.Mockito.*;
+
+class RegularReportDataTest {
+    private final RequestHeader header = mock(RequestHeader.class);
+    private final RegularApi api = mock(RegularApi.class);
+    private final RegularSettings settings = mock(RegularSettings.class);
+    private final AccountHelper accounts = mock(AccountHelper.class);
+    private final MemberConfirmations confirmations = mock(MemberConfirmations.class);
+    private final RegularMembers members = new RegularMembers(api, settings, accounts, confirmations);
+    private final RegularReports reports = new RegularReports(settings, members, accounts, api);
+    private final RegularReportData data = new RegularReportData(settings, accounts, reports, members, confirmations);
+    private final RegularSettings.Binding binding = new RegularSettings.Binding("ORG", "CIF", "8888", "master",
+            UUID.randomUUID(), "Example", "NON AUTO DEBIT");
+
+    @Test
+    void postingKeepsDebtorCodeAndOnlyAcknowledgesMatchingResponses() {
+        when(settings.company(header, "8888")).thenReturn(binding);
+        when(accounts.matchMasterAccountNo(eq(header), anyList())).thenReturn("master");
+        var rows = MemberFile.parse("list.txt", "001234567890|Example|10|July|A".getBytes(UTF_8), 1);
+        var response = new RegularApi.Payload("ORG", "checker", "8888", "001234567890", "Example",
+                BigDecimal.TEN, "July", "A", "2026-07-02 10:15:00", "IDR", null, null, null, null);
+        when(api.call(eq(header), eq(WRITE), eq("8888"), anyMap(), eq("ref"))).thenReturn(response);
+        members.execute(header, "8888", binding.contractNo(), "master", "ref", VA_BATCH_CREATE, rows);
+        verify(confirmations).save(binding, response, rows.getFirst());
+        when(api.call(eq(header), eq(WRITE), eq("8888"), anyMap(), eq("next"))).thenReturn(null);
+        assertThrows(UnconfirmedVAOperationException.class, () ->
+                members.execute(header, "8888", binding.contractNo(), "master", "next", VA_BATCH_CREATE, rows));
+        verifyNoMoreInteractions(confirmations);
+    }
+
+    @Test
+    void summaryRequiresMasterAccessEvenWhenCompanyMatches() {
+        when(settings.company(header, "8888")).thenReturn(binding);
+        assertThrows(BusinessException.class, () -> data.summary(header, new Filter("8888", null, null)));
+        verifyNoInteractions(api, confirmations);
+    }
+
+    @Test
+    void summaryReconcilesConfirmedRowsUntilReplicationCatchesUp() {
+        var member = new Member(binding.label(), "001234567890", "Example", "July", BigDecimal.TEN,
+                "2026-07-02 10:15:00", binding.customerType());
+        var pending = new MemberConfirmations.Change(UUID.randomUUID(), false, member);
+        var snapshot = new LinkedHashMap<String, Member>();
+        assertFalse(MemberConfirmations.apply(snapshot, pending));
+        assertEquals(member, snapshot.get(member.memberCode()));
+        assertTrue(MemberConfirmations.apply(snapshot, pending));
+        assertEquals(1, snapshot.size());
+        var deletion = new MemberConfirmations.Change(UUID.randomUUID(), true, member);
+        assertFalse(MemberConfirmations.apply(snapshot, deletion));
+        assertTrue(snapshot.isEmpty());
+        assertTrue(MemberConfirmations.apply(snapshot, deletion));
+    }
+
+    @Test
+    void historyUsesCompanyAndRangeAndRejectsForeignRows() {
+        when(settings.company(header, "8888")).thenReturn(binding);
+        when(accounts.matchMasterAccountNo(eq(header), anyList())).thenReturn("master");
+        var today = LocalDate.now(java.time.ZoneId.of("Asia/Jakarta")).toString();
+        var payment = new RegularApi.Payment("8888", "8888001234567890", "Example", "debtor", "ref",
+                today, "IDR", BigDecimal.TEN, null, null, null, null, null, null);
+        var response = new RegularApi.Payload("ORG", "user", null, null, null, null, null, null, null,
+                null, null, null, null, List.of(payment));
+        when(api.call(header, REPORT, "8888", Map.of("value_date_from", today, "value_date_to", today), null))
+                .thenReturn(response);
+        var row = data.history(header, new Filter("8888", today, today)).getFirst();
+        assertEquals("VA8888001234567890", row.vaNumber());
+        assertNull(row.transactionType());
+        assertThrows(BusinessException.class, () -> RegularReportData.transaction("1111", payment));
+    }
+
+    @Test
+    void inclusiveNinetyDaysAndJakartaRetention() {
+        LocalDate t = LocalDate.of(2027, 1, 2);
+        var defaults = RegularReportData.range(new Filter("8888", null, null), t);
+        assertEquals(t.minusDays(7), defaults.from());
+        assertEquals(t, defaults.to());
+        assertDoesNotThrow(() -> RegularReportData.range(new Filter("8888", t.minusDays(89).toString(), null), t));
+        for (var bad : List.of(new Filter("8888", t.minusDays(90).toString(), null),
+                new Filter("8888", "2026-01-01", "2026-01-02"), new Filter("8888", "2027-01-02", "2027-01-01"),
+                new Filter("8888", null, "2027-01-03"))) {
+            assertThrows(BusinessException.class, () -> RegularReportData.range(bad, t));
+        }
+    }
+}
diff --git a/ms-virtual-account-corp/ms-virtual-account-detail-corp-svc/src/main/java/com/ocbc/ms/va/detail/controller/RegularReportController.java b/ms-virtual-account-corp/ms-virtual-account-detail-corp-svc/src/main/java/com/ocbc/ms/va/detail/controller/RegularReportController.java
new file mode 100644
index 0000000..91043f3
--- /dev/null
+++ b/ms-virtual-account-corp/ms-virtual-account-detail-corp-svc/src/main/java/com/ocbc/ms/va/detail/controller/RegularReportController.java
@@ -0,0 +1,54 @@
+package com.ocbc.ms.va.detail.controller;
+
+import com.ocbc.ms.core.bean.RequestHeader;
+import com.ocbc.ms.cust.entitlement.sdk.annotation.ValidatedCustEntitlementAction;
+import com.ocbc.ms.va.detail.annotation.RequestHeaders;
+import com.ocbc.ms.va.detail.config.VAEntitlementActivateProxy;
+import com.ocbc.ms.va.detail.integration.regular.RegularReportData;
+import com.ocbc.ms.va.detail.integration.regular.RegularReportData.*;
+import com.ocbc.ms.va.detail.vo.ResponseVO;
+import lombok.RequiredArgsConstructor;
+import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
+import org.springframework.http.ResponseEntity;
+import org.springframework.web.bind.annotation.*;
+
+import java.util.List;
+
+import static com.ocbc.ms.va.detail.constant.Constant.MANAGE_VIRTUAL_ACCOUNT;
+
+@RestController
+@RequiredArgsConstructor
+@RequestMapping("/v1/mva/report")
+@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
+public class RegularReportController {
+    private final RegularReportData reports;
+
+    @RequestHeaders
+    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
+            customerActiveProxy = VAEntitlementActivateProxy.class)
+    @PostMapping("/company-code/list")
+    public ResponseEntity<ResponseVO<List<Company>>> companies(
+            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header) {
+        return ResponseEntity.ok(new ResponseVO<>(reports.companies(header)));
+    }
+
+    @RequestHeaders
+    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
+            customerActiveProxy = VAEntitlementActivateProxy.class)
+    @PostMapping("/regular/transaction-history")
+    public ResponseEntity<ResponseVO<List<Transaction>>> history(
+            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header,
+            @RequestBody Filter filter) {
+        return ResponseEntity.ok(new ResponseVO<>(reports.history(header, filter)));
+    }
+
+    @RequestHeaders
+    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
+            customerActiveProxy = VAEntitlementActivateProxy.class)
+    @PostMapping("/regular/member-summary")
+    public ResponseEntity<ResponseVO<List<Member>>> summary(
+            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header,
+            @RequestBody Filter filter) {
+        return ResponseEntity.ok(new ResponseVO<>(reports.summary(header, filter)));
+    }
+}
````

## Copy-ready

### `ms-filerepository/config/scripts/db/migration/id/sit/V3.1.20__regular_va_report_formats.sql`

````sql
-- V3.1.3 supplies the Transaction catalog, report names and access rules.
-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
UPDATE file_repository_id.t_fr_file_type ft
SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
FROM file_repository_id.t_fr_transaction_type tt
WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';

INSERT INTO file_repository_id.t_fr_file_type_format
    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
FROM file_repository_id.t_fr_file_type ft
JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
CROSS JOIN file_repository_id.t_fr_file_format ff
WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
  AND NOT EXISTS (
      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
  );
````

### `ms-filerepository/config/scripts/db/migration/id/sit_id/V3.1.20__regular_va_report_formats.sql`

````sql
-- V3.1.3 supplies the Transaction catalog, report names and access rules.
-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
UPDATE file_repository_id.t_fr_file_type ft
SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
FROM file_repository_id.t_fr_transaction_type tt
WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';

INSERT INTO file_repository_id.t_fr_file_type_format
    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
FROM file_repository_id.t_fr_file_type ft
JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
CROSS JOIN file_repository_id.t_fr_file_format ff
WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
  AND NOT EXISTS (
      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
  );
````

### `ms-filerepository/config/scripts/db/migration/id/uat/V3.1.20__regular_va_report_formats.sql`

````sql
-- V3.1.3 supplies the Transaction catalog, report names and access rules.
-- Set an initial tier for the two VA rows only. Preserve any operational overrides.
UPDATE file_repository_id.t_fr_file_type ft
SET tier = 1, upd_by = 'FLYWAY-SQL-SCRIPT', upd_time = CURRENT_TIMESTAMP, ver_nbr = ft.ver_nbr + 1
FROM file_repository_id.t_fr_transaction_type tt
WHERE tt.id = ft.transaction_type_id AND tt.code = 'RPT_TYP_TRX'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.tier IS NULL AND ft.sts_cd = 'A';

INSERT INTO file_repository_id.t_fr_file_type_format
    (id, file_type_id, file_format_id, crt_by, crt_time, sts_cd, ver_nbr, data_source)
SELECT gen_random_uuid(), ft.id, ff.id, 'FLYWAY-SQL-SCRIPT', CURRENT_TIMESTAMP, 'A', 0, 'MS'
FROM file_repository_id.t_fr_file_type ft
JOIN file_repository_id.t_fr_transaction_type tt ON tt.id = ft.transaction_type_id
CROSS JOIN file_repository_id.t_fr_file_format ff
WHERE tt.code = 'RPT_TYP_TRX' AND tt.sts_cd = 'A'
  AND ft.code IN ('ADMRPT010', 'ADMRPT011') AND ft.status = 'AVAILABLE' AND ft.sts_cd = 'A'
  AND ff.code IN ('pdf', 'csv') AND ff.status = 'AVAILABLE' AND ff.sts_cd = 'A'
  AND NOT EXISTS (
      SELECT 1 FROM file_repository_id.t_fr_file_type_format link
      WHERE link.file_type_id = ft.id AND link.file_format_id = ff.id
  );
````

### `ms-filerepository/ms-filerepository-svc/src/main/java/com/ocbc/ms/filerepository/websvc/service/query/FileQueryV2Service.java`

````java
package com.ocbc.ms.filerepository.websvc.service.query;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.core.exception.ValidationException;
import com.ocbc.ms.filerepository.model.dto.*;
import com.ocbc.ms.filerepository.model.dto.request.AdviceSearchDTO;
import com.ocbc.ms.filerepository.model.dto.request.BulkDownloadRequestDTO;
import com.ocbc.ms.filerepository.model.dto.request.DownloadRequestDTO;
import com.ocbc.ms.filerepository.model.dto.request.FileSearchDTO;
import com.ocbc.ms.filerepository.model.dto.response.DownloadResponseDTO;
import com.ocbc.ms.filerepository.model.dto.response.FiltersMetadataResponseDTO;
import com.ocbc.ms.filerepository.model.enums.*;
import com.ocbc.ms.filerepository.model.pseudo.ValidatorConfiguration;
import com.ocbc.ms.filerepository.websvc.config.EntitlementActivateConfig;
import com.ocbc.ms.filerepository.websvc.config.FileRepositoryProperties;
import com.ocbc.ms.filerepository.websvc.converter.entity.FileConverter;
import com.ocbc.ms.filerepository.websvc.entity.File;
import com.ocbc.ms.filerepository.websvc.entity.ReportNameMapping;
import com.ocbc.ms.filerepository.websvc.entity.StorePolicy;
import com.ocbc.ms.filerepository.websvc.repository.FileRepository;
import com.ocbc.ms.filerepository.websvc.repository.ReportNameMappingRepository;
import com.ocbc.ms.filerepository.websvc.repository.StorePolicyRepository;
import com.ocbc.ms.filerepository.websvc.service.datasync.bv.BvDataSyncSendService;
import com.ocbc.ms.filerepository.websvc.service.query.filename.IFileNameResolver;
import com.ocbc.ms.filerepository.websvc.util.MessageUtil;
import com.ocbc.ms.filerepository.websvc.util.compression.Compressor;
import com.ocbc.ms.filerepository.websvc.util.encryption.container.EncryptionContainer;
import com.ocbc.ms.filerepository.websvc.util.encryption.helper.EncryptionHelper;
import com.ocbc.ms.filerepository.websvc.util.storage.StorageService;
import com.ocbc.ms.filerepository.websvc.util.storage.StorageServiceFactory;
import com.ocbc.ms.filerepository.websvc.util.storage.container.StorageContainer;
import com.ocbc.ms.filerepository.websvc.util.validation.container.ValidatorContainer;
import com.ocbc.ms.filerepository.websvc.util.validation.helper.ValidatorHelper;
import com.ocbc.ms.filerepository.websvc.util.validation.impl.MandatoryValidator;
import com.ocbc.ms.filerepository.websvc.util.validation.impl.ReportDateValidator;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
import com.ocbc.ms.utility.core.util.LogContext;
import jakarta.validation.constraints.NotNull;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.io.FileUtils;
import org.apache.commons.lang3.StringUtils;
import org.modelmapper.ModelMapper;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.util.CollectionUtils;
import org.springframework.validation.annotation.Validated;

import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.time.LocalDate;
import java.util.*;
import java.util.stream.Collectors;

@Slf4j
@Service
@Transactional(readOnly = true)
@AllArgsConstructor
@Builder
@Validated
// Fortify Suppression: Path Manipulation - File paths constructed from internal config (downloadTemporaryFolder) + UUID processId, not user-supplied paths. // Fortify Suppression: Access Control: Database - Spring Data JPA findById/findByIdAndStatus uses parameterized query with UUID key. // Last modified on origin/sit: armando.fransisco, 2026-06-10, commit 2feacc2b.
public class FileQueryV2Service {

    private final FileRepository fileRepository;

    private final RequestSynchronizationManager requestSynchronizationManager;

    private final StorePolicyRepository storePolicyRepository;

    private final ReportNameMappingRepository reportNameMappingRepository;

    private final FileConverter fileConverter;

    private final StorageServiceFactory storageServiceFactory;

    private final EncryptionHelper encryptionHelper;

    private final ValidatorHelper validatorHelper;

    private final FileRepositoryProperties fileRepositoryProperties;

    private final IFileNameResolver fileNameResolver;

    @Qualifier("zipCompressor")
    private final Compressor compressor;

    private final LogContext logContext;

    private final FileTypeQueryService fileTypeQuery;

    private final ModelMapper modelMapper;

    private static final String DEFAULT_ESTATEMENT_PRODUCT_CODE = "ESTATEMENT";

    private final BvDataSyncSendService bvDataSyncSendService;

    private final ObjectMapper objectMapper;

    private final CustomerEntitlementQueryService customerEntitlementQueryService;

    private static final String NO_ENTITLEMENT = "You have no entitlement to access the file(s)";

    private final TransactionTypeQueryService transactionTypeQuery;

    private final FileFormatQueryService fileFormatQueryService;

    public FileDTO getFile(UUID id) {
        File file = fileRepository.findByIdAndStatus(id, FileStatus.UPLOAD_SUCCESS)
                .orElseThrow(() -> {
                    log.error(MessageUtil.FILE_ID_INVALID);
                    return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                });

        FileDTO fileDTO = null;
        if(Objects.nonNull(file)){
            fileDTO = fileConverter.convert(file);
        }
        if(Objects.nonNull(fileDTO) && Objects.nonNull(fileDTO.getDetail()))
            fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null);
        return fileDTO;
    }

    public DownloadResponseDTO downloadFile(DownloadRequestDTO downloadRequest, boolean isStaff, boolean isInternal) throws IOException {

        File file = fileRepository.findByIdAndStatus(downloadRequest.getId(), FileStatus.UPLOAD_SUCCESS)
                .orElseThrow(() -> {
                    log.error(MessageUtil.FILE_ID_INVALID);
                    return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                });

        ValidatorContainer container = new ObjectMapper().convertValue(file.getDetail().get(ValidatorContainer.FILE_VALIDATOR_CONTAINER_KEY), ValidatorContainer.class);

        if(!isInternal){
            container = validatorHelper.constructDownloadContainerWithParameter(container, Objects.requireNonNull(fileConverter.convert(file)), isStaff);
            validateFileRules(file, container);
            container.getContext().clear();
        }

        StorageService storageService = storageServiceFactory.getStorageService(file.getStorageType());
        StorageContainer storageContainer = new ObjectMapper().convertValue(file.getDetail().get(StorageContainer.FILE_STORAGE_CONTAINER_KEY), StorageContainer.class);

        storageContainer.getContext().put(DataSource.NAME, file.getDataSource());
        if (DataSource.BV.equals(file.getDataSource())){
            storageContainer.getContext().put("id", file.getDetail().get("id"));
        }

        // Unable to release is - part of response
        InputStream is = storageService.load(file.getId(), storageContainer);

        if (file.getEncryption() != null) {
            EncryptionContainer encryptionContainer = encryptionHelper.decryptInputStream(is, file);
            is = encryptionContainer.getInputStream();
        }

        // for sync data to bv kafka when file downloaded
        if(!isInternal) this.bvDataSyncSendService.downloadFile(file);

        return new DownloadResponseDTO(is, container.getFileName(), container.getOriginalFileSize());
    }

    public DownloadResponseDTO downloadFiles(@NotNull BulkDownloadRequestDTO bulkDownloadRequest, boolean isStaff) throws IOException {
        List<UUID> idList = bulkDownloadRequest.getIdList();
        // create temporary folder
        UUID processId = UUID.randomUUID();
        Map<String, Integer> fileNames = new HashMap<>();

        // perform validation for all file first
        for (UUID id : idList) {
            File file = fileRepository.findByIdAndStatus(id, FileStatus.UPLOAD_SUCCESS)
                    .orElseThrow(() -> {
                        log.error(MessageUtil.FILE_ID_INVALID);
                        return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                    });

            ValidatorContainer container = new ObjectMapper().convertValue(file.getDetail().get(ValidatorContainer.FILE_VALIDATOR_CONTAINER_KEY), ValidatorContainer.class);
            container = validatorHelper.constructDownloadContainerWithParameter(container, Objects.requireNonNull(fileConverter.convert(file)), isStaff);
            validateFileRules(file, container);
            container.getContext().clear();
        }

        for (UUID id : idList) {
            File file = fileRepository.findById(id)
                    .orElseThrow(() -> {
                        log.error(MessageUtil.FILE_ID_INVALID);
                        return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                    });

            StorageService storageService = storageServiceFactory.getStorageService(file.getStorageType());
            StorageContainer storageContainer = new ObjectMapper().convertValue(file.getDetail().get(StorageContainer.FILE_STORAGE_CONTAINER_KEY), StorageContainer.class);
            logContext.addContext("storageContainer", storageContainer);

            storageContainer.getContext().put(DataSource.NAME, file.getDataSource());
            if (DataSource.BV.equals(file.getDataSource())){
                storageContainer.getContext().put("id", file.getDetail().get("id"));
            }

            InputStream is = storageService.load(file.getId(), storageContainer);

            if (file.getEncryption() != null) {
                EncryptionContainer encryptionContainer = encryptionHelper.decryptInputStream(is, file);
                logContext.addContext("encryptionContainer", encryptionContainer);
                is = encryptionContainer.getInputStream();
            }

            java.io.File tempFile = new java.io.File(getFilePath(fileNames, processId, file));
            FileUtils.copyInputStreamToFile(is, tempFile);
            is.close();

            bvDataSyncSendService.downloadFile(file);
        }

        java.io.File tempFolder = new java.io.File(fileRepositoryProperties.getDownloadTemporaryFolder() + processId.toString());
        java.io.File destination = new java.io.File(fileRepositoryProperties.getDownloadTemporaryFolder() + processId.toString() + ".zip");
        compressor.compressFiles(tempFolder, destination);

        return new DownloadResponseDTO(new FileInputStream(destination),
                "attachment.zip",
                destination.length());
    }

    public Page<FileDTO> get(Pageable pageable, boolean isStaff) {
        List<FileStatus> fileStatusList = new ArrayList<>();
        fileStatusList.add(FileStatus.UPLOAD_SUCCESS);

        boolean checkEnabled = EntitlementActivateConfig.loadConfig();
        if (!checkEnabled) {
            return fileRepository.findByStatusIn(fileStatusList, pageable)
                    .map(fileConverter::convert);
        }

        List<FileFormatDTO> fileFormatList = availableFormats();
        if (fileFormatList.isEmpty()) {
            return new PageImpl<>(new ArrayList<>());
        }

        SearchDTO fileSearch = new SearchDTO();
        fileSearch.setFileStatuses(fileStatusList);
        fileSearch.setFileTypeCodeList(fileFormatList.stream().map(FileFormatDTO::getCode).toList());
        List<File> fileList = fileRepository.findCustomV2(fileSearch, pageable, isStaff);
        List<FileDTO> fileDtoList = fileList.stream().map(fileConverter::convert).toList();

        if (Objects.isNull(fileSearch.getTotalElements())) fileSearch.setTotalElements(0);
        return new PageImpl<>(fileDtoList, pageable, fileSearch.getTotalElements());
    }

    public List<FileDTO> get(Boolean isStaff) {
        int maxSearchDefaultMonths = fileRepositoryProperties.getMaxSearchDefaultMonths();

        SearchDTO fileSearch = new SearchDTO();
        fileSearch.setFileStatuses(List.of(FileStatus.UPLOAD_SUCCESS));
        fileSearch.setToFileDate(LocalDate.now());
        fileSearch.setFromFileDate(fileSearch.getToFileDate().minusMonths(maxSearchDefaultMonths));

        List<File> finalFileList = fileRepository.findCustomV2(fileSearch, Pageable.unpaged(), isStaff);
        List<FileDTO> fileDtoList = finalFileList.stream().map(fileConverter::convert).toList();
        fileDtoList.forEach(
                fileDTO -> {
                    if(Objects.nonNull(fileDTO) && Objects.nonNull(fileDTO.getDetail()))
                        fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null);
                }
        );

        return fileDtoList;
    }

    public Page<FileDTO> search(SearchDTO fileSearch, boolean isStaff) {

        Pageable pageable = constructPageable(fileSearch);

        List<FileTypeDTO> fileTypeList = isStaff? fileTypeQuery.getBasedOnStaffEntitlement(false): fileTypeQuery.getBasedOnCustomerEntitlement(false);
        if (Objects.isNull(fileTypeList) || fileTypeList.isEmpty()) {
            return new PageImpl<>(new ArrayList<>());
        }

        if (!isStaff && CollectionUtils.isEmpty(fileSearch.getFileTypeCodeList())) {
            List<FileFormatDTO> fileFormatList = availableFormats();
            if (fileFormatList.isEmpty()) return Page.empty(pageable);

            fileSearch.setFileTypeCodeList(fileFormatList.stream().map(FileFormatDTO::getCode).toList());
        }

        if (fileRepositoryProperties.isUseFileTypeMappingV2()) {
            HashSet<String> transactionTypeSet = new HashSet<>();

            String extraTransactionTypes = fileRepositoryProperties.getExtraTransactionTypes();
            if (StringUtils.isNotBlank(extraTransactionTypes)) {
                transactionTypeSet.addAll(List.of(extraTransactionTypes.split(",")));
            }

            addTransactionTypeCodeList(fileSearch, fileTypeList, transactionTypeSet, isStaff);
            if (CollectionUtils.isEmpty(fileSearch.getTransactionTypeCodeList())) return Page.empty(pageable);
        }

        log.info("[search] Find in t_fr_file");
        List<File> finalFileList = getFiles(isStaff, fileSearch, pageable);
        List<FileDTO> fileDtoList = finalFileList.stream().map(fileConverter::convert).toList();
        fileDtoList.forEach(
                fileDTO -> {
                    if(Objects.nonNull(fileDTO) && Objects.nonNull(fileDTO.getDetail()))
                        fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null);
                }
        );
        if (Objects.isNull(fileSearch.getTotalElements())) fileSearch.setTotalElements(0);
        return new PageImpl<>(fileDtoList, pageable, fileSearch.getTotalElements());
    }

    public Page<FileDTO> getStatementFiles(SearchDTO fileSearch){
        String jwtSub = requestSynchronizationManager.getCurrentRequestHeader().getJwtSub();
        Pageable pageable = constructPageable(fileSearch);
        List<FileTypeDTO> fileTypeList = fileTypeQuery.getBasedOnCustomerEntitlement(false);

        if (Objects.isNull(fileTypeList) || fileTypeList.isEmpty()) {
            log.info("[getStatementFiles] this user is not entitled, fileTypeList empty {}", jwtSub);
            return new PageImpl<>(new ArrayList<>());
        }

        boolean isEntitled = fileTypeList
                .stream()
                .anyMatch(fileTypeDTO -> fileTypeDTO.getCode().equals(DEFAULT_ESTATEMENT_PRODUCT_CODE));

        if (!isEntitled) {
            log.info("[getStatementFiles] this user is not entitled {}", jwtSub);
            return new PageImpl<>(new ArrayList<>());
        }

//        set transaction type to estatement
        List<String> transactionTypes = List.of(DEFAULT_ESTATEMENT_PRODUCT_CODE);
        fileSearch.setTransactionTypeCodeList(transactionTypes);

        List<FileFormatDTO> fileFormatList = fileFormatQueryService.get(
                PageRequest.of(0, 20, Sort.by(getListOrder("code")))
        ).getContent().stream().toList();
        fileSearch.setFileTypeCodeList(fileFormatList.stream().map(FileFormatDTO::getCode).toList());

        List<File> finalFileList = getFiles(false, fileSearch, pageable);
        List<FileDTO> fileDtoList = finalFileList.stream().map(fileConverter::convert).collect(Collectors.toList());
        fileDtoList.forEach(
                fileDTO -> {
                    if(Objects.nonNull(fileDTO) && Objects.nonNull(fileDTO.getDetail()))
                        fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null);
                }
        );
        if (Objects.isNull(fileSearch.getTotalElements())) fileSearch.setTotalElements(0);
        return new PageImpl<>(fileDtoList, pageable, fileSearch.getTotalElements());
    }

    private Pageable constructPageable(SearchDTO fileSearch) {
        if (Objects.isNull(fileSearch.getPageNo())) fileSearch.setPageNo(1);
        if (Objects.isNull(fileSearch.getPageSize())) fileSearch.setPageSize(10);
        if (Objects.isNull(fileSearch.getSortBy())) fileSearch.setSortBy(FileConstants.SORT_BY_CREATED_TIME.getVal());

        return PageRequest.of(Math.max(fileSearch.getPageNo() - 1, 0), fileSearch.getPageSize(), Sort.by(getListOrder(fileSearch.getSortBy())));
    }

    private List<File> getFiles(boolean isStaff, SearchDTO fileSearch, Pageable pageable) {
        List<File> finalFileList = new ArrayList<>();
        if (fileRepositoryProperties.isDefaultSearchFileDateEnable() && Objects.isNull(fileSearch.getFromFileDate())) {
            finalFileList = fetchPortalReportFiles(isStaff, fileSearch, pageable, finalFileList);
        } else {
            finalFileList = fileRepository.findCustomV2(fileSearch, pageable, isStaff);
        }
        return finalFileList;
    }

    private List<File> fetchPortalReportFiles(boolean isStaff, SearchDTO fileSearch, Pageable pageable, List<File> finalFileList) {
        int searchDefaultMonths = fileRepositoryProperties.getSearchDefaultMonths();
        int maxSearchDefaultMonths = fileRepositoryProperties.getMaxSearchDefaultMonths();
        LocalDate toFileDate = LocalDate.now();
        LocalDate endFileDate = toFileDate.minusMonths(maxSearchDefaultMonths);
        while (true) {
            LocalDate fromFileDate = toFileDate.minusMonths(searchDefaultMonths);
            if (fromFileDate.isBefore(endFileDate)) {
                fromFileDate = endFileDate;
            }
            fileSearch.setFromFileDate(fromFileDate);
            fileSearch.setToFileDate(toFileDate);
            List<File> fileList = fileRepository.findCustomV2(fileSearch, pageable, isStaff);
            if (!CollectionUtils.isEmpty(fileList)) {
                finalFileList.addAll(fileList);
            }
            if (finalFileList.size() >= 10 || fromFileDate.isEqual(endFileDate)) {
                finalFileList = finalFileList.size() > 10 ? finalFileList.subList(0, 10) : finalFileList;
                break;
            }
            toFileDate = toFileDate.minusMonths(searchDefaultMonths);
        }
        return finalFileList;
    }

    // V2 filters fileFormat, not the report code. Use the same catalog as /v2/files/metadata.
    private List<FileFormatDTO> availableFormats() {
        return fileFormatQueryService.get(Pageable.unpaged(Sort.by(getListOrder("code")))).getContent();
    }

    private void addTransactionTypeCodeList(SearchDTO search, List<FileTypeDTO> entitledTypes,
                                            Set<String> codes, boolean staff) {
        List<String> selected = search.getTransactionTypeCodeList();
        boolean all = CollectionUtils.isEmpty(selected);
        if (!all && staff) return;
        if (!all) codes.retainAll(selected);
        for (FileTypeDTO fileType : entitledTypes) {
            TransactionTypeDTO type = fileType.getTransactionType();
            if (type == null || StringUtils.isBlank(type.getCode())) continue;
            if (all || selected.contains(type.getCode())
                    || type.getDescription() != null && selected.contains(type.getDescription())) {
                codes.add(type.getCode());
            }
        }
        search.setTransactionTypeCodeList(new ArrayList<>(codes));
    }

    private String getFilePath(Map<String, Integer> fileNames, UUID processId, File file) {
        String fileName = fileNameResolver.getFileName(file, fileNames);
        String basePath = fileRepositoryProperties.getDownloadTemporaryFolder() + processId;
        // Fortify Suppression: Path Manipulation — Path is canonicalized and validated (normalize + startsWith) to prevent traversal. fileName from DB (stored at upload time). // Last modified on origin/sit: armando.fransisco, 2026-02-04, commit a43ef3fe.
        java.nio.file.Path resolved = java.nio.file.Paths.get(basePath, fileName).normalize();
        if (!resolved.startsWith(java.nio.file.Paths.get(basePath).normalize())) {
            throw new SecurityException("Invalid file name: path traversal detected");
        }
        return resolved.toString();
    }

    private void validateFileRules(File file, ValidatorContainer downloadRequestContainer) {

        logContext.addContext("file",file);

        List<ValidatorConfiguration> rules;
        Optional<StorePolicy> optionalStorePolicy = storePolicyRepository.findFirstByNameAndStatusOrderByCreatedTime((String)file.getDetail().get(ReportHeaderConstants.REPORT_ID.getVal()), StorePolicyStatus.AVAILABLE);
        if(optionalStorePolicy.isPresent()){
            List<ValidatorConfiguration> finalRules = new ArrayList<>();
            optionalStorePolicy.get().getValidations().stream()
                    .filter(val -> !MandatoryValidator.NAME.equals(val.getName()) && !ReportDateValidator.NAME.equals(val.getName()))
                    .forEach(val -> {
                        ValidatorConfiguration validatorConfiguration = new ValidatorConfiguration();
                        validatorConfiguration.setName(val.getName());
                        validatorConfiguration.setParameters(val.getParameters());
                        finalRules.add(validatorConfiguration);
                    });
            rules = finalRules;
        }
        else if(file.getFileGroup() != null && file.getFileGroup().getRules() != null)  rules = file.getFileGroup().getRules();
        else if(file.getRules() != null) rules = file.getRules();
        else return;

        rules = validatorHelper.constructRulesWithParameter(rules, file.getDetail());
        validatorHelper.applyValidatorConfiguration(rules, downloadRequestContainer);

    }

    private List<Sort.Order> getListOrder(String sortByStr){
        List<String> sortByList = Arrays.stream(sortByStr.split(",")).toList();
        List<Sort.Order> orders = new ArrayList<>();
        sortByList.forEach(
                item -> {
                    String property = item.trim().split(" ")[0];
                    Sort.Order order;
                    if(item.toUpperCase().contains(FileConstants.ASC.getVal()))
                        order = new Sort.Order(Sort.Direction.ASC, property);
                    else
                        order = new Sort.Order(Sort.Direction.DESC, property);
                    orders.add(order);
                }
        );
        return orders;
    }

    public void fileEntitlementChecking(UUID fileId, boolean isStaff, ActionConstants action) {
        validateFile(fileId, isStaff, action);
    }

    public void filesEntitlementChecking(List<UUID> fileIds, boolean isStaff, ActionConstants action) {
        fileIds.forEach(fileId -> validateFile(fileId, isStaff, action));
    }

    public void validateFile(UUID fileId, boolean isStaff, ActionConstants action){
        log.info("Validate file - fileId:" + fileId + ", isStaff:" + isStaff + ", action:" + action.getVal());
        List<FileTypeDTO> fileTypeList = isStaff? fileTypeQuery.getBasedOnStaffEntitlement(false): fileTypeQuery.getBasedOnCustomerEntitlement(false);
        log.debug("fileTypeList : {}",fileTypeList);

        File file = fileRepository.findByIdAndStatus(fileId, FileStatus.UPLOAD_SUCCESS)
                .orElseThrow(() -> {
                    log.error(MessageUtil.FILE_ID_INVALID);
                    return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                });

        // for trade module attachment, must pass in file type = 'DEFAULT_FL' and transaction type = product code
        // skipReportId need to include 'DEFAULT_FL'
        String fileTypeCode = (String) file.getDetail().get(Constants.FILE_TYPE.getVal());
        log.debug("fileTypeCode : {}", fileTypeCode );
        String transactionType = (String) file.getDetail().get(Constants.TRANSACTION_TYPE.getVal());
        log.debug("transactionType : {}", transactionType);
        //Check if special requirement for TRADE fileTypeCode="TRADEAD010" and transactionType="RPT_TYP_TR"
        if(fileTypeCode.equals("TRADEAD010") && transactionType.equals("RPT_TYP_TR")) {
            transactionType = (String) file.getDetail().get(Constants.PRODUCT_FAMILY_CODE.getVal());
        }
        List<ReportNameMapping> reportNameMappingList = reportNameMappingRepository.findByReportIdAndProdCode(fileTypeCode, transactionType);
        log.debug("reportNameMappingList : {}", reportNameMappingList);

        boolean checkEnabled = EntitlementActivateConfig.loadConfig();
        log.debug("Validate function: {}", checkEnabled);
        // validate function
        if(checkEnabled){
            boolean mappingSkipEntitlement = Objects.nonNull(reportNameMappingList) && reportNameMappingList.stream().anyMatch(reportNameMapping -> StrictAccess.LOW.equals(reportNameMapping.getStrictAccess()));
            log.debug("mappingSkipEntitlement : {}", mappingSkipEntitlement);
            boolean fileTypeEntitled = fileTypeList.stream().anyMatch(fileType -> fileType.getCode().equals(fileTypeCode));
            log.debug("fileTypeEntitled : {}", fileTypeEntitled);

            // if the person not entitled and map not need skip
            boolean notEntitledAndNotSkip = !fileTypeEntitled && !mappingSkipEntitlement;
            log.debug("notEntitledAndNotSkip : {}", notEntitledAndNotSkip);
            // delete for trade module (mapping = LOW) staff not able to delete
            boolean staffCantDelete = mappingSkipEntitlement && isStaff && ActionConstants.DELETE.equals(action);
            log.debug("staffCantDelete : {} , action : {}", staffCantDelete, action);
            if (notEntitledAndNotSkip || staffCantDelete) {
                throw new ValidationException(FileRepositoryErrorCode.NO_ENTITLEMENT_EXCEPTION, NO_ENTITLEMENT);
            }
        }

        // validate organization
        boolean mappingCheckAcctNumOnly = Objects.nonNull(reportNameMappingList) && reportNameMappingList.stream().anyMatch(ReportNameMapping::isCheckAcctNumOnly);
        if(mappingCheckAcctNumOnly) validateAcctNumOnly(file);
        else validateOrgId(isStaff, file);

        // validate strict access - only creator can access (skip if not configure)
        validateStrictAccess(file);
    }

    // if no report id, cannot find, not strict access
    // for ISO20022, must pass in report id and transaction type, else will skip this
    public void validateStrictAccess(File file){
        String transactionType = (String) file.getDetail().get(Constants.TRANSACTION_TYPE.getVal());
        String reportId = (String) file.getDetail().get(ReportHeaderConstants.REPORT_ID.getVal());

        List<ReportNameMapping> reportNameMappingList = reportNameMappingRepository.findByReportIdAndProdCode(reportId, transactionType);
        if(Objects.isNull(reportNameMappingList)) reportNameMappingList = new ArrayList<>();

        boolean strictAccess = reportNameMappingList.stream().anyMatch(reportNameMapping -> StrictAccess.HIGH.equals(reportNameMapping.getStrictAccess()));
        if(strictAccess){
            String fileUserId = (String) file.getDetail().get(Constants.CREATED_BY.getVal());
            String reqUserId = requestSynchronizationManager.getCurrentRequestHeader().getUserId();
            if(Objects.isNull(fileUserId) || Objects.isNull(reqUserId) || !reqUserId.equals(fileUserId))
                throw new ValidationException(FileRepositoryErrorCode.NO_ENTITLEMENT_EXCEPTION, NO_ENTITLEMENT);
        }
    }

    public void validateOrgId(boolean isStaff, File file){
        if(!isStaff) {
            String fileOrgId = (String) file.getDetail().get(Constants.ORG_ID.getVal());
            String requestOrgId = requestSynchronizationManager.getCurrentRequestHeader().getOrgId();

            String fileCifNumber = (String) file.getDetail().get(ReportHeaderConstants.CIF_NUMBER.getVal());
            String requestCifNumber = requestSynchronizationManager.getCurrentRequestHeader().getCifNo();
            if(Objects.isNull(fileOrgId)){
                if(!requestCifNumber.equals(fileCifNumber)){
                    log.error(MessageUtil.CIF_NUM_NOT_MATCH);
                    throw new ValidationException(FileRepositoryErrorCode.NO_ENTITLEMENT_EXCEPTION, MessageUtil.INTERNAL_ERROR);
                }
            } else {
                if(!requestOrgId.equals(fileOrgId)){
                    log.error(MessageUtil.ORG_ID_NOT_MATCH);
                    throw new ValidationException(FileRepositoryErrorCode.NO_ENTITLEMENT_EXCEPTION, MessageUtil.INTERNAL_ERROR);
                }
            }
        }
    }

    public void validateAcctNumOnly(File file){
        String acctNum = (String) file.getDetail().get(ReportHeaderConstants.ACCOUNT_NUMBER.getVal());
        List<String> accountEntitlementItemDTOS = customerEntitlementQueryService.getEntitledAccounts();
        log.info("Account entitled: {}", accountEntitlementItemDTOS);
        if(!accountEntitlementItemDTOS.contains(acctNum)){
            log.error(MessageUtil.ACCT_NUM_NOT_MATCH);
            throw new ValidationException(FileRepositoryErrorCode.NO_ENTITLEMENT_EXCEPTION, MessageUtil.INTERNAL_ERROR);
        }
    }

    public Page<FileDTO> searchSubscriberFile(FileSearchDTO fileSearchDTO) {
        SearchDTO fileSearch = modelMapper.map(fileSearchDTO, SearchDTO.class);
        if (Objects.isNull(fileSearch.getSortBy())) fileSearch.setSortBy(FileConstants.SORT_BY_CREATED_TIME.getVal());
        if (Objects.isNull(fileSearch.getPageSize())) fileSearch.setPageSize(10);
        if (Objects.isNull(fileSearch.getPageNo())) fileSearch.setPageNo(1);

        Pageable pageable = PageRequest.of(Math.max(fileSearch.getPageNo() - 1, 0), fileSearch.getPageSize(), Sort.by(getListOrder(fileSearch.getSortBy())));

        List<File> fileList = fileRepository.findCustomV2(fileSearch, pageable, true);
        List<FileDTO> fileDtoList = fileList.stream().map(fileConverter::convert).toList();
        fileDtoList.forEach(
                fileDTO -> fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null)
        );

        if (Objects.isNull(fileSearch.getTotalElements())) fileSearch.setTotalElements(0);
        return new PageImpl<>(fileDtoList, pageable, fileSearch.getTotalElements());
    }

    public DownloadResponseDTO subscriberDownloadFile(DownloadRequestDTO downloadRequest) throws IOException {

        File file = fileRepository.findByIdAndStatus(downloadRequest.getId(), FileStatus.UPLOAD_SUCCESS)
                .orElseThrow(() -> {
                    log.error(MessageUtil.FILE_ID_INVALID);
                    return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                });

        ValidatorContainer container = new ObjectMapper().convertValue(file.getDetail().get(ValidatorContainer.FILE_VALIDATOR_CONTAINER_KEY), ValidatorContainer.class);

        StorageService storageService = storageServiceFactory.getStorageService(file.getStorageType());
        StorageContainer storageContainer = new ObjectMapper().convertValue(file.getDetail().get(StorageContainer.FILE_STORAGE_CONTAINER_KEY), StorageContainer.class);

        storageContainer.getContext().put(DataSource.NAME, file.getDataSource());
        if (DataSource.BV.equals(file.getDataSource())){
            storageContainer.getContext().put("id", file.getDetail().get("id"));
        }

        // Unable to release is - part of response
        InputStream is = storageService.load(file.getId(), storageContainer);

        if (file.getEncryption() != null) {
            EncryptionContainer encryptionContainer = encryptionHelper.decryptInputStream(is, file);
            is = encryptionContainer.getInputStream();
        }

        // for sync data to bv kafka when file downloaded
        this.bvDataSyncSendService.downloadFile(file);

        return new DownloadResponseDTO(is, container.getFileName(), container.getOriginalFileSize());
    }


    public DownloadResponseDTO subscriberDownloadFiles(@NotNull BulkDownloadRequestDTO bulkDownloadRequest) throws IOException {
        List<UUID> fileIdList = bulkDownloadRequest.getIdList();
        // create temporary folder
        UUID processId = UUID.randomUUID();
        Map<String, Integer> fileNames = new HashMap<>();

        for (UUID id : fileIdList) {
            File fileEntity = fileRepository.findByIdAndStatus(id, FileStatus.UPLOAD_SUCCESS)
                    .orElseThrow(() -> {
                        log.error(MessageUtil.FILE_ID_INVALID);
                        return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                    });

            StorageService storageService = storageServiceFactory.getStorageService(fileEntity.getStorageType());
            StorageContainer storageContainer = new ObjectMapper().convertValue(fileEntity.getDetail().get(StorageContainer.FILE_STORAGE_CONTAINER_KEY), StorageContainer.class);
            logContext.addContext("storageContainer", storageContainer);

            storageContainer.getContext().put(DataSource.NAME, fileEntity.getDataSource());
            if (DataSource.BV.equals(fileEntity.getDataSource())){
                storageContainer.getContext().put("id", fileEntity.getDetail().get("id"));
            }

            InputStream is = storageService.load(fileEntity.getId(), storageContainer);

            if (fileEntity.getEncryption() != null) {
                EncryptionContainer encryptionContainer = encryptionHelper.decryptInputStream(is, fileEntity);
                is = encryptionContainer.getInputStream();
                logContext.addContext("encryptionContainer", encryptionContainer);
            }

            java.io.File tempFile = new java.io.File(getFilePath(fileNames, processId, fileEntity));
            FileUtils.copyInputStreamToFile(is, tempFile);
            is.close();

            bvDataSyncSendService.downloadFile(fileEntity);
        }

        java.io.File temporaryFolder = new java.io.File(fileRepositoryProperties.getDownloadTemporaryFolder() + processId.toString());
        java.io.File destinationFolder = new java.io.File(fileRepositoryProperties.getDownloadTemporaryFolder() + processId.toString() + ".zip");
        compressor.compressFiles(temporaryFolder, destinationFolder);

        return new DownloadResponseDTO(new FileInputStream(destinationFolder),
                "attachment.zip",
                destinationFolder.length());
    }

    public void getFileIdBasedOnBvId(DownloadRequestDTO downloadRequestDTO){
        File file = fileRepository.findByBvFileId(downloadRequestDTO.getBvId())
                .orElseThrow(() -> {
                    log.error(MessageUtil.FILE_ID_INVALID);
                    return new GenericBadException(FileRepositoryErrorCode.ENTITY_NOT_FOUND, MessageUtil.INTERNAL_ERROR);
                });
        downloadRequestDTO.setId(file.getId());
    }

    public Page<FileDTO> adviceSearch(AdviceSearchDTO adviceSearchDTO) {
        SearchDTO fileSearch = modelMapper.map(adviceSearchDTO, SearchDTO.class);
        if (Objects.isNull(fileSearch.getPageNo())) fileSearch.setPageNo(1);
        if (Objects.isNull(fileSearch.getPageSize())) fileSearch.setPageSize(10);
        if (Objects.isNull(fileSearch.getSortBy())) fileSearch.setSortBy(FileConstants.SORT_BY_CREATED_TIME.getVal());

        Pageable pageable = PageRequest.of(Math.max(fileSearch.getPageNo() - 1, 0), fileSearch.getPageSize(), Sort.by(getListOrder(fileSearch.getSortBy())));

        log.info("[trade search] Find in t_fr_file");
        List<File> fileList = fileRepository.findCustomAdvicesV2(fileSearch, pageable);
        List<FileDTO> fileDtoList = fileList.stream().map(fileConverter::convert).toList();
        fileDtoList.forEach(
                fileDTO -> {
                    if(Objects.nonNull(fileDTO) && Objects.nonNull(fileDTO.getDetail()))
                        log.info("file name: {}", fileDTO.getName());
                    fileDTO.getDetail().put(StorageContainer.FILE_STORAGE_CONTAINER_KEY, null);
                }
        );
        if (Objects.isNull(fileSearch.getTotalElements())) fileSearch.setTotalElements(0);
        return new PageImpl<>(fileDtoList, pageable, fileSearch.getTotalElements());
    }

    public FiltersMetadataResponseDTO getFiltersMetadata(Boolean isStaff) {
        //init
        int maxSearchDefaultMonths = fileRepositoryProperties.getMaxSearchDefaultMonths();
        List<String> transactionTypesDropdown = Arrays.stream(fileRepositoryProperties.getTransactionTypesIdDropdown().split(",")).toList();
        List<FileTypeDTO> fileTypeList = Boolean.TRUE.equals(isStaff) ? fileTypeQuery.getBasedOnStaffEntitlement(false): fileTypeQuery.getBasedOnCustomerEntitlement(false);
        List<FileFormatDTO> fileFormatList = availableFormats();
        List<TransactionTypeDTO> transactionTypeList = transactionTypeQuery.getByCodeList(transactionTypesDropdown);

        SearchDTO fileSearch = new SearchDTO();
        if (Objects.isNull(fileSearch.getSortBy())) fileSearch.setSortBy(FileConstants.SORT_BY_CREATED_TIME.getVal());
        fileSearch.setToFileDate(LocalDate.now());
        fileSearch.setFromFileDate(fileSearch.getToFileDate().minusMonths(maxSearchDefaultMonths));
        fileSearch.setFileStatuses(List.of(FileStatus.valueOf(FileStatus.UPLOAD_SUCCESS.getValue())));
        fileSearch.setTransactionTypeCodeList(transactionTypeList.stream().map(TransactionTypeDTO::getCode).toList());
        fileSearch.setFileTypeCodeList(fileFormatList.stream().map(FileFormatDTO::getCode).toList());

        //find all created_by
        List<File> finalFileList = fileRepository.findCustomV2(fileSearch, Pageable.unpaged(Sort.by(getListOrder(fileSearch.getSortBy()))), isStaff);
        DateRangeDto dateRange = DateRangeDto.builder()
                .min(fileSearch.getFromFileDate().toString())
                .max(fileSearch.getToFileDate().toString())
                .build();

        return FiltersMetadataResponseDTO.builder()
                .categories(transactionTypeList.stream().map(TransactionTypeDTO::getDescription).toList())
                .reportNames(fileTypeList.stream().map(FileTypeDTO::getDescription).toList())
                .fileTypes(fileFormatList.stream().map(FileFormatDTO::getCode).toList())
                .dateRange(dateRange)
                .createdBy(finalFileList.stream().map(file -> file.getDetail().get(Constants.CREATED_BY.getVal()).toString()).distinct().toList())
                .build();
    }
}
````

### `ms-filerepository/ms-filerepository-svc/src/test/java/com/ocbc/ms/filerepository/websvc/service/query/RegularVaFileSearchTest.java`

````java
package com.ocbc.ms.filerepository.websvc.service.query;

import com.ocbc.ms.filerepository.model.dto.*;
import com.ocbc.ms.filerepository.websvc.config.FileRepositoryProperties;
import com.ocbc.ms.filerepository.websvc.converter.entity.FileConverter;
import com.ocbc.ms.filerepository.websvc.repository.FileRepository;
import org.junit.jupiter.api.Test;
import org.springframework.data.domain.PageImpl;
import org.springframework.data.domain.Pageable;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class RegularVaFileSearchTest {
    @Test
    void customerSearchAcceptsCategoryOrCodeAndUsesAllAvailableFormats() {
        var properties = new FileRepositoryProperties();
        properties.setUseFileTypeMappingV2(true);
        properties.setExtraTransactionTypes("TR_RPT_ALL");
        var types = mock(FileTypeQueryService.class);
        var formats = mock(FileFormatQueryService.class);
        var files = mock(FileRepository.class);
        var transaction = TransactionTypeDTO.builder().code("RPT_TYP_TRX").description("Transaction").build();
        when(types.getBasedOnCustomerEntitlement(false)).thenReturn(List.of(
                FileTypeDTO.builder().transactionType(transaction).code("ADMRPT010").build()));
        when(formats.get(any(Pageable.class))).thenAnswer(call -> {
            assertTrue(call.<Pageable>getArgument(0).isUnpaged());
            return new PageImpl<>(List.of(FileFormatDTO.builder().code("pdf").build(),
                    FileFormatDTO.builder().code("csv").build()));
        });
        when(files.findCustomV2(any(), any(), eq(false))).thenReturn(List.of());
        var service = FileQueryV2Service.builder().fileRepository(files).fileTypeQuery(types)
                .fileConverter(mock(FileConverter.class))
                .fileFormatQueryService(formats).fileRepositoryProperties(properties).build();
        for (String category : List.of("Transaction", "RPT_TYP_TRX")) {
            var search = new SearchDTO();
            search.setTransactionTypeCodeList(List.of(category));
            service.search(search, false);
            assertEquals(List.of("RPT_TYP_TRX"), search.getTransactionTypeCodeList());
            assertEquals(List.of("pdf", "csv"), search.getFileTypeCodeList());
        }
        var other = new SearchDTO();
        other.setTransactionTypeCodeList(List.of("Unrelated"));
        other.setFileTypeCodeList(List.of("pdf"));
        assertTrue(service.search(other, false).isEmpty());
        verify(files, times(2)).findCustomV2(any(), any(), eq(false));
    }
}
````

### `ms-report/docs/id/regular-va.md`

````markdown
# Laporan VA Regular Indonesia

## Konfigurasi

- Gunakan migrasi ms-report ID V2.00 dan V2.07 di config/db.migration/id/additional_id. Template pelanggan menggunakan entitlement ADMRPTC010 dan ADMRPTC011. Kategori VirtualAccount menunjuk ke tipe Transaction. Pastikan cache template sudah mengambil data migrasi.
- Untuk ms-virtual-account-corp gunakan migrasi ID sampai V1.20 serta konfigurasi va.regular sesuai docs/mva-id.md. Sinkronkan binding dari Virtual Account Setup BBO. Kontrak api-subs saat ini belum menyediakan endpoint daftar setup.
- report.regular-va.base-url mengarah ke service VA, default http://ms-virtual-account-detail-corp:8080. Gunakan URL dasar yang sesuai deployment tanpa /v1.
- Di ms-filerepository gunakan master V3.1.3 kemudian migrasi V3.1.20 pada jalur Flyway ID yang aktif. Sumber untuk sit, sit_id dan uat disediakan terpisah sesuai struktur repo. Terapkan satu jalur sesuai environment. Migrasi mengisi tier kosong dengan 1 dan menghubungkan kedua tipe file dengan master format pdf dan csv. Pastikan kedua format sudah aktif dan lokasi migrasi deployment memuat skrip tersebut.
- Gunakan ms.common.report.file-upload.remote-upload-url untuk upload customer ke /v2/files dengan store policy DEFAULT_ID_S3. Nilai default report.regular-va.download-url memakai ms.host.filerepository ditambah /v2/files/content. Bila ada override lama, arahkan ke endpoint customer yang sama.

## File Repository

| Laporan | Entitlement ms-report | File type dan report ID di File Repository | Kategori |
| --- | --- | --- | --- |
| Transaction History | ADMRPTC010 | ADMRPT010 | RPT_TYP_TRX |
| Member Summary | ADMRPTC011 | ADMRPT011 | RPT_TYP_TRX |

Selain akses MVA dan template, pengguna perlu hak VIEW File Repository dan hak atas tipe file terkait. Gunakan katalog File Repository ID untuk izin tersebut. Kode template customer memiliki arti berbeda pada katalog lama. Konfigurasi ID V2 juga perlu menyertakan RPT_TYP_TRX dalam daftar kategori dan extra transaction types dropdown.

Upload asinkron mengirim multipart inputFile dan uploadRequest. Respons 201 baru dianggap berhasil bila file.status bernilai UPLOAD_SUCCESS dan file.id adalah UUID. Status UPLOAD_FAILED tidak menghasilkan ID unduhan. Pengambilan ulang menggunakan POST /v2/files/content dengan id dari hasil upload untuk memeriksa ulang akses pengguna, termasuk ketika hasil juga tersimpan di ms-report.

GET /v2/files/metadata menyediakan pilihan kategori, nama laporan dan format. Contoh body POST /v2/files/search berikut mencari Transaction History. Gunakan ADMRPT011 untuk Member Summary. Kategori menerima Transaction atau RPT_TYP_TRX.

    {"transactionTypeCodeList":["Transaction"],"fileTypeCodeList":["pdf","csv"],"fileStatuses":["UPLOAD_SUCCESS"],"detail":{"reportId":"ADMRPT010"}}

## Pilihan laporan

Pakai header customer Indonesia yang sama untuk semua panggilan. GET /v1/report-name-detail/list menampilkan template sesuai entitlement. Pilih id dari reportNameTemplateDTO menurut cd dan settings.fileUploadRequestDTO.mimeType. GET /v1/regular-va/company-code/list mengembalikan array code dan label yang boleh diakses. Pertahankan nol di depan code.

| Laporan | Format | templateKey | Alias |
| --- | --- | --- | --- |
| Regular Virtual Account Transaction History | PDF | 518e1d2c-7f8c-4e63-bdd5-f3e9d1bc2d27 | ADMRPTC010_PDF |
| Regular Virtual Account Transaction History | CSV | 09dcf220-c3a7-4fd7-881b-50d686cad35b | ADMRPTC010_CSV |
| Regular Virtual Account Member Summary | PDF | 29a03fec-b853-40fc-b9da-0dfafb71d039 | ADMRPTC011_PDF |
| Regular Virtual Account Member Summary | CSV | dac598f6-7576-45b0-a689-764eb6a12edd | ADMRPTC011_CSV |

## Unduhan

POST /v1/generate-report-sync menerima JSON dan mengembalikan byte PDF atau CSV. Ambil nama file dari Content-Disposition. Kirim filter saja. Identitas pencetak berasal dari sesi. Service mengambil semua baris yang sesuai dari VA.

Contoh Transaction History dengan rentang tanggal eksplisit, maksimal 90 hari termasuk kedua tanggal. Hilangkan kedua tanggal untuk T-7 sampai T di Jakarta. Tanggal di masa depan dan sebelum T dikurangi satu tahun ditolak.

```json
{
  "templateKey": "ADMRPTC010_PDF",
  "parameters": {
    "P_VA_CODE": "8888",
    "P_FROM_DATE": "2026-09-01",
    "P_TO_DATE": "2026-09-30"
  }
}
```

Contoh Member Summary untuk daftar terkini. PDF mencetak tanggal Jakarta saat laporan dibuat.

```json
{
  "templateKey": "ADMRPTC011_CSV",
  "parameters": { "P_VA_CODE": "8888" }
}
```

POST /v1/generate-report-async menerima body yang sama. Gunakan requestId dari respons untuk GET /v1/report-result/{requestId} dan GET /v1/report-result/{requestId}/result. Akses dibatasi ke pengguna dan organisasi pembuat selama satu tahun. File Repository mengatur retensi fisik. POST /v1/generate-report-async-wait mengembalikan file bila siap, atau report-request-id untuk mengambil hasil sesudah timeout. File sinkron dikirim langsung dan hanya dapat diambil ulang jika penyimpanan hasil diaktifkan.

## Sumber dan batasan

- Transaction History menggunakan va_number, va_name, remark1 sampai remark3 dan amount dari getreport. transaction_date saat ini berasal dari TIME_OF_INSERT. DAO provider menggunakan YYYYDDD untuk filter, sehingga pergantian tahun perlu diverifikasi pada provider. channel, transaction_code dan transaction_description dipakai bila tersedia. Nilai mata uang dalam transaction_type tidak dicetak sebagai jenis transaksi.
- Member Summary menggunakan virtual_account_no, virtual_account_name, bill_description, bill_amount dan submit_date dari getmemberva serta konfirmasi yang belum tereplikasi. Kode member di CSV diawali apostrof. Jenis nasabah dan nama perusahaan mengikuti metadata yang tersedia. Kolom tanpa data dibiarkan kosong.
- Laporan kosong tetap memuat header. Kegagalan akses, respons provider tidak valid dan kegagalan upload berakhir dengan kesalahan.
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/config/RegularVaReportConfig.java`

````java
package com.ocbc.ms.report.config;

import com.ocbc.ms.report.service.ITransactionReportService;
import com.ocbc.ms.report.service.id.RegularVaHistoryReport;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class RegularVaReportConfig {
    @Bean("ADMRPTC010_PDF")
    public ITransactionReportService regularVaPdf(RegularVaHistoryReport renderer) {
        return request -> renderer.render(request, RegularVaTemplate.HISTORY_PDF);
    }

    @Bean("ADMRPTC010_CSV")
    public ITransactionReportService regularVaCsv(RegularVaHistoryReport renderer) {
        return request -> renderer.render(request, RegularVaTemplate.HISTORY_CSV);
    }
    @Bean("ADMRPTC011_PDF")
    public ITransactionReportService regularVaMemberPdf(RegularVaHistoryReport renderer) {
        return request -> renderer.render(request, RegularVaTemplate.MEMBER_PDF);
    }

    @Bean("ADMRPTC011_CSV")
    public ITransactionReportService regularVaMemberCsv(RegularVaHistoryReport renderer) {
        return request -> renderer.render(request, RegularVaTemplate.MEMBER_CSV);
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/adapter/elixir/ReportServiceFileUpload.java`

````java
package com.ocbc.ms.report.core.adapter.elixir;

import java.io.Serializable;
import java.time.LocalDateTime;
import java.util.*;

import com.ocbc.ms.report.model.enums.EntitlementClientType;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import org.apache.logging.log4j.util.Strings;
import org.modelmapper.ModelMapper;
import org.springframework.core.io.ByteArrayResource;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.converter.json.MappingJackson2HttpMessageConverter;
import org.springframework.stereotype.Component;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.util.StringUtils;
import org.springframework.web.client.RestTemplate;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.filerepository.model.dto.FileDTO;
import com.ocbc.ms.filerepository.model.dto.request.UploadRequestDTO;
import com.ocbc.ms.filerepository.model.dto.response.UploadResponseDTO;
import com.ocbc.ms.report.core.property.FileUploadConfig;
import com.ocbc.ms.report.core.property.ReportProperty;
import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.JobMessageDTO;
import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.model.dto.ReportTemplateDTO;
import com.ocbc.ms.report.model.enums.ReportErrorCode;
import com.ocbc.ms.report.model.enums.ReportStatus;

import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Component
@AllArgsConstructor
public class ReportServiceFileUpload {
	private ReportProperty property;
	private ObjectMapper reportObjectMapper;
	private ModelMapper reportModelMapper;
    private RestTemplate restTemplateClient;
    
    private ReportServiceHelper helper;
    
	public UploadRequestDTO upload(JobMessageDTO jobMessageDTO) {
    	try {
			return uploadFileRepo(jobMessageDTO);
		} 
		catch (Exception e) {
			jobMessageDTO.getReportResultDTO().setStatus(ReportStatus.FAILED_FILE_UPLOAD);
            if (RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey()) != null) {
                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA repository upload failed");
            }
			log.error("Exception when uploading result: " + e, e);
			throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Exception when uploading result: " + e);
		}
    }
	
	private UploadRequestDTO uploadFileRepo(JobMessageDTO jobMessageDTO) 
			throws JsonProcessingException {
		ReportResultDTO result = jobMessageDTO.getReportResultDTO();
		log.debug("File Repo Upload, jobMessageDTO: {}", jobMessageDTO);
		
		// Init
		UploadRequestDTO uploadRequestDTO = initUploadRequestDTO(jobMessageDTO);
		
		//Construct Rest entity Body
		String fileName = uploadRequestDTO.getFile().getName();
		HttpHeaders filePartHeaders = new HttpHeaders();
        var va = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey());
        filePartHeaders.setContentType(va == null ? MediaType.APPLICATION_OCTET_STREAM
                : MediaType.parseMediaType(uploadRequestDTO.getMimeType()));
		HttpEntity<ByteArrayResource> filePart = new HttpEntity<>(new ByteArrayResource(result.getResult()) {
			@Override
			public String getFilename() {
				return fileName;
			}
		}, filePartHeaders);
		MultiValueMap<String, Object> body = new LinkedMultiValueMap<>();
		body.add("inputFile", filePart); //file
		body.add("uploadRequest", reportObjectMapper.writeValueAsString(uploadRequestDTO)); //json

		//Construct Rest entity Header
		HttpHeaders headers = new HttpHeaders();
		headers.setContentType(MediaType.MULTIPART_FORM_DATA);
		
		//add authentication  to headers
		ReportRequestDTO reportJobRequest = jobMessageDTO.getReportRequestDTO();
		Set<String> keySet=reportJobRequest.getHeaders().keySet();
		keySet.forEach(
				key->{if(!key.equalsIgnoreCase("CONTENT-TYPE"))headers.add(key, reportJobRequest.getHeaders().get(key));});
		headers.remove("host");
		HttpEntity<MultiValueMap<String, Object>> requestEntity = new HttpEntity<>(body, headers);
        if (va != null) {
            var response = restTemplateClient.postForEntity(property.getFileUpload().getRemoteUploadUrl(),
                    requestEntity, byte[].class);
            if (!response.getStatusCode().is2xxSuccessful() || response.getBody() == null) {
                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Missing file receipt");
            }
            // FileV2Controller returns 201 even when storage has failed. Never publish a failed file ID.
            var file = reportObjectMapper.readTree(new String(response.getBody(), java.nio.charset.StandardCharsets.UTF_8))
                    .path("file");
            String id = file.path("id").asText("");
            if (!"UPLOAD_SUCCESS".equals(file.path("status").asText()) || !UUID.fromString(id).toString().equalsIgnoreCase(id)) {
                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Invalid file receipt");
            }
            result.getResultDetails().put(RegularVaTemplate.FILE_ID, id);
            return uploadRequestDTO;
        }
		MappingJackson2HttpMessageConverter converter =
				new MappingJackson2HttpMessageConverter();
		converter.setSupportedMediaTypes(Arrays.asList(
				MediaType.APPLICATION_OCTET_STREAM));
		restTemplateClient.getMessageConverters().add(converter);

		// Split BBO and CFO
		EntitlementClientType effectiveEntitlementClientType = property.getEffectiveEntitlementClientType(jobMessageDTO.getEntitlementClientType());
		if(EntitlementClientType.STAFF.equals(effectiveEntitlementClientType))
			restTemplateClient.postForEntity(property.getFileUpload().getBboRemoteUploadUrl(), requestEntity, UploadResponseDTO.class);
		else
			restTemplateClient.postForEntity(property.getFileUpload().getRemoteUploadUrl(), requestEntity, UploadResponseDTO.class);

		// return
		log.debug("File Repo Upload completed");
		return uploadRequestDTO;
	}
	
	private UploadRequestDTO initUploadRequestDTO(JobMessageDTO jobMessageDTO) {
		// init
		String fileName = Optional.ofNullable(jobMessageDTO.getReportRequestDTO().getFileUploadRequestDTO())
				.map(UploadRequestDTO::getFile)
				.map(FileDTO::getName)
				.orElse(null);
		ReportTemplateDTO reportTemplateDTO = jobMessageDTO.getReportTemplateDTO();
        var va = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey());
        if (va != null) {
            fileName = Objects.requireNonNull(jobMessageDTO.getReportResultDTO().getFileName());
        }
		UploadRequestDTO uploadRequestDTO = mergeUploadRequestDTO(
				reportTemplateDTO.getSettings().getFileUploadRequestDTO(),
				jobMessageDTO.getReportRequestDTO().getFileUploadRequestDTO());
		
		// do mapping
		FileDTO fileDTO = uploadRequestDTO.getFile();
		fileDTO.setName(fileName == null
				? Objects.toString(helper.transformParameters(fileDTO.getName(), jobMessageDTO), Strings.EMPTY)
				: fileName);
		Map<String, Serializable> fileDetail = fileDTO.getDetail();
		if (fileDetail != null) {
			fileDetail.forEach((k, v) -> 
				fileDetail.put(k, helper.transformParameters((String) v, jobMessageDTO)));
		}
        if (va != null) {
            String type = va.repositoryType();
            String format = va.pdf ? "pdf" : "csv";
            fileDetail.put("transactionType", "RPT_TYP_TRX");
            fileDetail.put("fileType", type);
            fileDetail.put("reportId", type);
            fileDetail.put("reportCode", type);
            fileDetail.put("fileFormat", format);
            fileDetail.put("contentFileExtension", format);
            uploadRequestDTO.setKind("report");
            fileDTO.setFileDate(LocalDateTime.now(java.time.ZoneId.of("Asia/Jakarta")));
        } else {
            fileDTO.setFileDate(LocalDateTime.now());
        }
		fileDTO.setDetail(fileDetail);
		uploadRequestDTO.setFile(fileDTO);
		
		// Store policy name
		String storePolicyName = uploadRequestDTO.getStorePolicyName(); // defined by request / template
		if (StringUtils.isEmpty(storePolicyName))
			storePolicyName = getStorePolicyName(reportTemplateDTO); // not defined, use existing rule
		uploadRequestDTO.setStorePolicyName(storePolicyName);
		
		// return
		jobMessageDTO.getReportRequestDTO().setFileUploadRequestDTO(uploadRequestDTO);
		log.debug("uploadRequestDTO: {}", uploadRequestDTO);
		return uploadRequestDTO;
	}
	
	/**
	 * Merge DB and request data
	 * @param jobMessageDTO job detail
	 * @return merged upload request 
	 */
	private UploadRequestDTO mergeUploadRequestDTO(UploadRequestDTO dbUploadRequestDTO,
			UploadRequestDTO requestUploadRequestDTO) {
		// Validate
		if (dbUploadRequestDTO == null || dbUploadRequestDTO.getFile() == null)
			throw new GenericBadException(ReportErrorCode.INVALID_INPUT,
					new String[] {"dbUploadRequestDTO should not be null: " + dbUploadRequestDTO});
		
		// init
		Map<String, Serializable> detail;
		
		// DB data
		FileDTO dbFileDTO = dbUploadRequestDTO.getFile();
		if (dbFileDTO.getDetail() != null) {
			detail = new HashMap<>(dbFileDTO.getDetail()); // always new, so would not effect existing
		}
		else {
			detail = new HashMap<>();
		}
		
		// Request data
		if (requestUploadRequestDTO == null) {
			requestUploadRequestDTO = new UploadRequestDTO();
		}
		if (requestUploadRequestDTO.getFile() == null) {
			requestUploadRequestDTO.setFile(new FileDTO());
		}
		FileDTO requestFileDTO = requestUploadRequestDTO.getFile();
		if (requestFileDTO.getDetail() != null) {
			detail.putAll(requestFileDTO.getDetail());
		}
		
		// merge, return
		reportModelMapper.map(dbFileDTO, requestFileDTO);
		reportModelMapper.map(dbUploadRequestDTO, requestUploadRequestDTO);
		requestFileDTO.setDetail(detail);
		requestUploadRequestDTO.setFile(requestFileDTO);
		return requestUploadRequestDTO;
	}
	
	private String getStorePolicyName(ReportTemplateDTO reportTemplateDTO) {
		// using property value if enabled
		FileUploadConfig fileUploadConfig = property.getFileUpload();
		if (Boolean.TRUE.equals(fileUploadConfig.getStorePolicyNameEnabled()))
			return fileUploadConfig.getStorePolicyName();
			
		// Use report name
		return reportTemplateDTO.getCode();
	}
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/config/ReportConfiguration.java`

````java
package com.ocbc.ms.report.core.config;

import java.util.concurrent.ConcurrentHashMap;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.CountDownLatch;

import org.modelmapper.ModelMapper;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.util.Pair;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.annotation.EnableScheduling;

import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import com.ocbc.ms.report.model.dto.ReportResultDTO;

@Configuration
@EnableAsync
@EnableCaching
@EnableScheduling
public class ReportConfiguration {
	@Bean
	public Map<UUID, Pair<CountDownLatch, ReportResultDTO>> reportResultMap() {
		return new ConcurrentHashMap<>();
	}
	
	@Bean
	public ObjectMapper reportObjectMapper() {
		ObjectMapper objectMapper = new ObjectMapper();
		objectMapper.registerModule(new JavaTimeModule());
		objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
		return objectMapper;
	}
	
	@Bean
	public ModelMapper reportModelMapper() {
		ModelMapper reportModelMapper = new ModelMapper();
		reportModelMapper.getConfiguration().setAmbiguityIgnored(true);
		reportModelMapper.getConfiguration().setSkipNullEnabled(true);
		return reportModelMapper;
	}
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/core/utils/ReportServiceHelper.java`

````java
package com.ocbc.ms.report.core.utils;

import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.cust.entitlement.sdk.model.account.AccountEntitlementDTO;
import com.ocbc.ms.cust.entitlement.sdk.model.account.AccountEntitlementItemDTO;
import com.ocbc.ms.report.adapter.kafka.enums.TemplateParameterKafka;
import com.ocbc.ms.report.core.config.Constant;
import com.ocbc.ms.report.core.property.ElixirConfig;
import com.ocbc.ms.report.core.property.KafkaConfig;
import com.ocbc.ms.report.core.property.ReportProperty;
import com.ocbc.ms.report.core.property.SuperuserConfig;
import com.ocbc.ms.report.model.dto.*;
import com.ocbc.ms.report.model.dto.external.CorporateAccountDetailVO;
import com.ocbc.ms.report.model.enums.*;
import com.ocbc.ms.report.service.ReportEntitlementService;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import org.springframework.http.ContentDisposition;
import org.springframework.http.MediaType;
import com.ocbc.ms.report.service.command.ReportResultCommandService;
import com.ocbc.ms.report.service.notification.ReportNotificationService;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
import lombok.AllArgsConstructor;
import lombok.NoArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.exception.ExceptionUtils;
import org.apache.logging.log4j.util.Strings;
import org.modelmapper.Conditions;
import org.modelmapper.ModelMapper;
import org.modelmapper.convention.MatchingStrategies;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.autoconfigure.kafka.KafkaProperties;
import org.springframework.data.util.Pair;
import org.springframework.http.CacheControl;
import org.springframework.http.HttpHeaders;
import org.springframework.stereotype.Component;
import org.springframework.util.StringUtils;

import jakarta.validation.constraints.NotNull;
import java.io.Serializable;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ThreadLocalRandom;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

import static com.ocbc.ms.report.core.config.Constant.PARAM_START_TIME;

@Slf4j
@Component
@NoArgsConstructor
@AllArgsConstructor
public class ReportServiceHelper {
	public static final String RECORDS_SEPARATOR = ",";
	public static final String PARAMETER_PREFIX = "#{";
	public static final String PARAMETER_SUFFIX = "}";
	public static final String PLACEHOLDER_SEPARATOR = "-";
	public static final String PLACEHOLDER_PREFIX_ORACLE_ID = "OID";
	public static final String ALL_ACCOUNT = "ALL_ACCOUNT";
	
	@Autowired(required = false) 
	private RequestSynchronizationManager requestSynchronizationManager; // may not available on handler
	
	@Autowired private ReportProperty property;
	@Autowired private Map<UUID, Pair<CountDownLatch, ReportResultDTO>> reportResultMap;
	@Autowired private KafkaProperties kafkaProperties;
	@Autowired private ReportNotificationService reportNotificationService;
	@Autowired private ReportResultCommandService reportResultCommandService;

	public static String getPartitioner(JobMessageDTO jobMessageDTO, String requestPartitioner) {
		ReportTemplateDTO templateDTO = jobMessageDTO.getReportTemplateDTO();
		if (requestPartitioner == null && templateDTO !=null)
			return templateDTO.getPartitioner();
		return requestPartitioner;
	}

	public long getEffectiveTimeout(JobMessageDTO jobMessageDTO) {
		// init
		Long effectiveTimeout = 60L; // default value
		
		// DB
		Long dbTimeout = jobMessageDTO.getReportTemplateDTO().getSettings().getTimeout();
		if (dbTimeout != null) {
			effectiveTimeout = dbTimeout;
		}
		
		// Property setting, if defined 
		Long propertyTimeOut = property.getDefaultResultTimeout();
		if (propertyTimeOut != null) {
			effectiveTimeout = propertyTimeOut;
		}
		
		// Use request value if exist
		Long requestTimeOut = jobMessageDTO.getReportRequestDTO().getResultTimeout();
		if (requestTimeOut != null) {
			if (requestTimeOut > effectiveTimeout)
				throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "requestTimeOut: " + requestTimeOut + 
						" should be less than effectiveTimeout: " + effectiveTimeout + 
						", dbTimeout: " + dbTimeout + ", propertyTimeOut: " + propertyTimeOut);
			effectiveTimeout = requestTimeOut;
		}
		
		// return
		log.debug("effectiveTimeout: {}", effectiveTimeout);
		return effectiveTimeout;
	}
	
	public long getEffectiveResourceTimeout(ReportRequestDTO request) {
		Long effectiveResourceTimeout = request.getResultTimeout();
		if (effectiveResourceTimeout == null) 
			effectiveResourceTimeout = property.getDefaultResourceTimeout();
		return effectiveResourceTimeout;
	}
	
	public boolean isLatchExists(UUID requestId) {
		Pair<CountDownLatch, ReportResultDTO> pair = reportResultMap.get(requestId);
		boolean isLatchExists = (pair != null); // Server restarted / triggered from another pod, waiting request will not receive data
		
		// return
		log.debug("requestId: {}, isLatchExists: {}", requestId, isLatchExists); 
		return isLatchExists;
	}
	
    // An async-wait timeout removes the entry atomically. A late result must go to File Repository.
    public boolean deliverRegularVa(ReportResultDTO result) {
        var delivered = reportResultMap.computeIfPresent(result.getRequestId(),
                (id, waiting) -> Pair.of(waiting.getFirst(), result));
        if (delivered == null) return false;
        delivered.getFirst().countDown();
        return true;
    }

	public void resultCompleted(ReportResultDTO result) {
        if (result.getReportJobRequest() != null
                && RegularVaTemplate.find(result.getReportJobRequest().getTemplateKey()) != null) {
            deliverRegularVa(result);
            return;
        }
		UUID requestId = result.getRequestId();
		if (!isLatchExists(requestId)) {
			log.debug("In memory CountDownLatch is not found for, requestId: {}", requestId); // Server restarted, waiting request will not receive data
			return;			
		}
		
		// return result to API caller
		Pair<CountDownLatch, ReportResultDTO> pair = reportResultMap.get(requestId);
		CountDownLatch latch = pair.getFirst();
		reportResultMap.put(requestId, Pair.of(latch, result));
		latch.countDown(); // Countdown
	}
	
	public ElixirConfig getEffectiveElixirConfig(JobMessageDTO jobMessageDTO) {
		// init
		ElixirConfig effectiveConfig = ElixirConfig.builder().build();
		ModelMapper modelMapper = getModelMapper();
		String engineCode = jobMessageDTO.getDefaultHandlerEngineCode(); // indirect triggering, no DB data
		if (engineCode == null) {
			// direct triggering, use Default DB setting
			ReportEngineDTO reportEngineDTO = jobMessageDTO.getReportEngineDTO();
			engineCode = reportEngineDTO.getCode();
			Map<String, String> parameters = reportEngineDTO.getParameters();
			modelMapper.map(parameters, effectiveConfig); 
			log.trace("Default DB setting, parameters: {}, effectiveConfig: {}", parameters, effectiveConfig);
		}
		
		// Overriden by property setting, if defined
		ElixirConfig propertyConfig = property.getElixir().get(engineCode);
		if (propertyConfig != null) {
			log.trace("Overriding with property value, propertyConfig: {}, effectiveConfig: {}", propertyConfig, effectiveConfig);
			modelMapper.map(propertyConfig, effectiveConfig);
		}
		
		// Use request value if exist
		Map<String, String> parameters = jobMessageDTO.getReportRequestDTO().getParameters();
		if (parameters != null) {
			log.trace("Overriding with request value, parameters: {}, effectiveConfig: {}", parameters, effectiveConfig);
			modelMapper.map(parameters, effectiveConfig);
		}
		
		// return
		log.debug("effectiveConfig: {}", effectiveConfig);
		return effectiveConfig;
	}
	
	public KafkaConfig getEffectiveKafkaConfig(JobMessageDTO jobMessageDTO) {
		// init
		ReportEngineDTO reportEngineDTO = jobMessageDTO.getReportEngineDTO();
		ModelMapper modelMapper = getModelMapper();
		
		// Default DB setting
		Map<String, String> parameters = reportEngineDTO.getParameters();
		KafkaConfig effectiveConfig = modelMapper.map(parameters, KafkaConfig.class); 
		log.trace("Default DB setting, parameters={}", parameters);
		
		// Overriden by property setting, if defined
		KafkaConfig propertyConfig = property.getKafka();
		if (propertyConfig != null) {
			log.trace("Overriding with property value, propertyConfig: {}", propertyConfig);
			modelMapper.map(propertyConfig, effectiveConfig);
		}
		
		// Use request value if exist
		parameters = jobMessageDTO.getReportRequestDTO().getParameters();
		if (parameters != null) {
			log.trace("Overriding with request value, parameters: {}", parameters);
			modelMapper.map(parameters, effectiveConfig);
		}
		
		// return
		log.debug("effectiveConfig: {}", effectiveConfig);
		return effectiveConfig;
	}
	
	public String getEffectiveKafkaTopic(JobMessageDTO jobMessageDTO) {
		// Request / DB
		String topic = getTemplateParameterValue(jobMessageDTO, TemplateParameterKafka.DEFAULT_TOPIC.getValue());
		
		// Property
		if (topic == null) 
			topic = property.getKafka().getDefaultHandlerTopic();
		
		// Kafka Default
		if (topic == null)
			topic = kafkaProperties.getTemplate().getDefaultTopic();
		return topic;
	}
	
	public static String getTemplateParameterValue(JobMessageDTO jobMessageDTO, String parameterKey) {
		// using value from single request
		String value = jobMessageDTO.getReportRequestDTO().getParameters().get(parameterKey);
		if (value != null) {
			log.debug("Using request parameter parameterKey: {}, value:{}", parameterKey, value);
			return value;
		}
		
		// using default value from template
		Map<String, String> templateParameters = jobMessageDTO.getReportTemplateDTO().getParameters();
		if (templateParameters != null) {
			value = templateParameters.get(parameterKey); 
			log.debug("Using request parameter parameterKey: {}, value:{}", parameterKey, value);
			return value;
		}
		
		return null;
	}
	
	public String getProducerClientId() {
		String producerId = property.getKafka().getProducerId();
		if (producerId == null && kafkaProperties.getProducer() != null) 
			producerId = kafkaProperties.getProducer().getClientId();
		return producerId;
	}
	
	public static long getStartTime(ReportRequestDTO request) {
		String paramStartTime = request.getParameters().get(PARAM_START_TIME);
		if (!StringUtils.isEmpty(paramStartTime)) {
			return Long.parseLong(paramStartTime);
		}
		return System.nanoTime();
	}
	
	public static Map<String, String> appendException(Map<String, String> resultDetails, String message) {
		if (resultDetails == null) 
			resultDetails = new HashMap<>();
		long count = resultDetails.keySet().stream().filter(key -> key.startsWith(ResultDetailKey.Constants.EXCEPTION)).count();
		resultDetails.put(ResultDetailKey.Constants.EXCEPTION + (count+1), message);
		return resultDetails;
	}
	
	public ModelMapper getModelMapper() {
		ModelMapper modelMapper = new ModelMapper();
		modelMapper.getConfiguration().setAmbiguityIgnored(true);
		modelMapper.getConfiguration().setPropertyCondition(Conditions.isNotNull());
		modelMapper.getConfiguration().setMatchingStrategy(MatchingStrategies.STRICT);
		return modelMapper;
	}
	
	public static String getRequestAccountTokenId(ReportTemplateDTO reportTemplateDTO,
			ReportRequestDTO reportRequestDTO) {
		String accountTokenIdKey = getRequestMappingKey(reportTemplateDTO.getSettings(),
				TemplateParameterPlaceholder.ACCOUNT_ID);
		return reportRequestDTO.getParameters().get(accountTokenIdKey);
	}
	
	public String transformAccountTokenId(List<CorporateAccountDetailVO> corporateAccountDetailVOs) {
		// validate
		if (corporateAccountDetailVOs == null)
			return Strings.EMPTY;
		
		// Using tokenId
		if (!Boolean.TRUE.equals(property.getTransformAccountTokenId())) {
			List<String> accountTokenIds = corporateAccountDetailVOs.stream()
					.map(CorporateAccountDetailVO::getAccTokenId)
					.collect(Collectors.toList());
			String reportTokenIds = org.apache.commons.lang3.StringUtils.join(accountTokenIds, "','");
			reportTokenIds = org.apache.commons.lang3.StringUtils.wrap(reportTokenIds, "'");
			return reportTokenIds;
		}
				
		// Using accountId, elixir / ORACLE format
		List<String> accountIds = corporateAccountDetailVOs.stream()
				.map(CorporateAccountDetailVO::getId)
				.collect(Collectors.toList());
		String reportAccountIds = org.apache.commons.lang3.StringUtils.join(accountIds, "','");
		reportAccountIds = org.apache.commons.lang3.StringUtils.wrap(reportAccountIds, "'");
		reportAccountIds = org.apache.commons.lang3.StringUtils.remove(reportAccountIds, '-'); // remove hypen
		reportAccountIds = reportAccountIds.toUpperCase(); // upper case, this format used by Elixir server to query to oracle DB
		return reportAccountIds;
	}
	
	public Serializable transformParameters(String parameter, JobMessageDTO jobMessageDTO) {
		// validate
		if (StringUtils.isEmpty(parameter) || !parameter.contains(PARAMETER_PREFIX))
			return parameter;
		
		// Scan placeholder
		Serializable transformed = parameter;
		Pattern pattern = Pattern.compile(Pattern.quote(PARAMETER_PREFIX) + "(.*?)" + Pattern.quote(PARAMETER_SUFFIX));
		Matcher matcher = pattern.matcher(parameter);
		while(matcher.find()) {
			String match = matcher.group(); // prefix+format+placeholder+suffix, eg: <PARAMETER_PREFIX>'OID-P_ACCOUNT_NO<PARAMETER_SUFFIX>
			
			// Placeholder key
			String placeHolder = TemplateParameterPlaceholder.stream()
					.filter(placeholder -> match.contains(placeholder.getValue()))
					.findFirst()
					.orElseThrow(() -> new GenericBadException(ReportErrorCode.INVALID_INPUT, "unknown placeholder: " + match))
					.getValue();
			
			// Placeholder value
			String[] prefixSuffix = match.split(placeHolder);
			Serializable placeHolderValue = transformParametersJWT(placeHolder, prefixSuffix);
			if (placeHolderValue == null)
				placeHolderValue = transformParametersAccounts(placeHolder, prefixSuffix,
						jobMessageDTO.getCorporateAccountDetailVOs());
			if (placeHolderValue == null)
				placeHolderValue = transformParametersEntitlement(placeHolder, prefixSuffix,
						jobMessageDTO.getAccountEntitlementDTO(), 
						jobMessageDTO.getReportTemplateDTO());
			if (placeHolderValue == null)
				placeHolderValue = transformParametersOthers(placeHolder, prefixSuffix);
			
			// If null, replace placeholder with "" 
			if (placeHolderValue == null)
				placeHolderValue = Strings.EMPTY;
			
			// Replace current matches value
			if (placeHolderValue.getClass() == String.class) 
				transformed = ((String) transformed).replace(match, Objects.toString(placeHolderValue, Strings.EMPTY));
			else {
				// list could not be combined with with other word, eg: ${P_ACCOUNTS}_someother_value
				transformed = placeHolderValue;
				break;
			}
		}
		
		// Nullify if only empty string
		if (Strings.EMPTY.equals(transformed))
			transformed = null;
		
		// return
		log.debug("parameter: {}, transformed: {}", parameter, transformed);
		return transformed;
	}
	
	private String transformParametersJWT(String placeHolder, String[] prefixSuffix) {
		// Placeholder from JWT values
		if (requestSynchronizationManager == null) {
			log.warn("requestSynchronizationManager is null, skipping JWT placeholder assignments");
			return null;
		}
		
		String placeHolderValue = null;
		switch (placeHolder) {
			case TemplateParameterPlaceholder.Constants.JWT_ORG_ID:
				placeHolderValue = requestSynchronizationManager.getCurrentOrgId(); 
				break;
			case TemplateParameterPlaceholder.Constants.JWT_ORG_NAME:
				requestSynchronizationManager.getCurrentOrgId(); // validate UtilityCoreErrorCode.MISSING_JWT_TOKEN
				Map<String, Object> jwtCustom = requestSynchronizationManager.getCurrentRequestHeader().getJwtCustom();
				placeHolderValue = Objects.nonNull(jwtCustom) ? (String) jwtCustom.get("org_name") : "";
				break;
			case TemplateParameterPlaceholder.Constants.JWT_USER_ID:
				placeHolderValue = requestSynchronizationManager.getCurrentUserUUID().toString();
				break;
			case TemplateParameterPlaceholder.Constants.JWT_AUDIT_USER_ID:
				placeHolderValue = requestSynchronizationManager.getUserIdForAudit();
				break;
			case TemplateParameterPlaceholder.Constants.JWT_LOGIN_ID:
				placeHolderValue = requestSynchronizationManager.getLoginId(); 
				break;
			case TemplateParameterPlaceholder.Constants.JWT_LEGAL_NAME:
				placeHolderValue = requestSynchronizationManager.getLegalName();
				break;
			case TemplateParameterPlaceholder.Constants.JWT_SUBJECT_TYPE:
				placeHolderValue = requestSynchronizationManager.getSubjectType();
				break;
			case TemplateParameterPlaceholder.Constants.JWT_CLIENT_IP_ADDRESS:
				placeHolderValue = requestSynchronizationManager.getClientIpAddress();
				break;
			case TemplateParameterPlaceholder.Constants.JWT_IDENTITY_ASSURANCE_LEVEL:
				placeHolderValue = requestSynchronizationManager.getIdentityAssuranceLevel();
				break;
			default:
				break;
		}
		
		return formatPlaceholderValue(placeHolderValue, prefixSuffix);
	}
	
	private Serializable transformParametersAccounts(String placeHolder, String[] prefixSuffix, List<CorporateAccountDetailVO> corporateAccountDetailVOs) {
		// Placeholder from Accounts list
		if (corporateAccountDetailVOs == null || corporateAccountDetailVOs.isEmpty())
			return null;
		
		Serializable placeHolderValue = null;
		switch (placeHolder) {
			case TemplateParameterPlaceholder.Constants.ACCOUNT_ID:
				List<String> accountIds = corporateAccountDetailVOs.stream()
						.map(o -> formatPlaceholderValue(o.getId(), prefixSuffix))
						.collect(Collectors.toList());
				placeHolderValue = org.apache.commons.lang3.StringUtils.join(accountIds, RECORDS_SEPARATOR);
				break;
			case TemplateParameterPlaceholder.Constants.ACCOUNT_NO_FILENAME:
				if (corporateAccountDetailVOs.size() > 1)
					placeHolderValue = getDefaultPlaceholderValue(ALL_ACCOUNT, "All_Accounts");
				else 
					placeHolderValue = getJoinedAccountNo(corporateAccountDetailVOs, prefixSuffix);
				break;
			case TemplateParameterPlaceholder.Constants.ACCOUNT_NO:
				placeHolderValue = getJoinedAccountNo(corporateAccountDetailVOs, prefixSuffix);
				break;
			case TemplateParameterPlaceholder.Constants.ACCOUNT_CURRENCY:
				List<String> accountCurrencies = corporateAccountDetailVOs.stream()
						.map(o -> formatPlaceholderValue(o.getCurrency(), prefixSuffix))
						.collect(Collectors.toList());
				placeHolderValue = org.apache.commons.lang3.StringUtils.join(accountCurrencies, RECORDS_SEPARATOR);
				break;
			case TemplateParameterPlaceholder.Constants.ACCOUNT_TYPE:
				List<String> accountTypes = corporateAccountDetailVOs.stream()
						.map(o -> formatPlaceholderValue(o.getAccountType(), prefixSuffix))
						.collect(Collectors.toList());
				placeHolderValue = org.apache.commons.lang3.StringUtils.join(accountTypes, RECORDS_SEPARATOR);
				break;
			case TemplateParameterPlaceholder.Constants.ACCOUNTS:
				placeHolderValue = corporateAccountDetailVOs.stream()
						.map(o -> CorporateAccountDetailVO.builder()
									.id(formatPlaceholderValue(o.getId(), prefixSuffix))
									.accountNo(formatPlaceholderValue(o.getAccountNo(), prefixSuffix))
									.currency(formatPlaceholderValue(o.getCurrency(), prefixSuffix)).build())
						.collect(Collectors.toCollection(ArrayList::new));
				break;
			default:
				break;
		}
		
		return placeHolderValue;
	}
	
	private String transformParametersEntitlement(String placeHolder, String[] prefixSuffix,
			AccountEntitlementDTO accountEntitlementDTO, ReportTemplateDTO reportTemplateDTO) {
		// validate
		if (reportTemplateDTO == null || reportTemplateDTO.getSettings() == null)
			return null;

		// process
		String placeHolderValue = null;
		if (TemplateParameterPlaceholder.Constants.VIEW_SENSITIVE.equals(placeHolder)) {
			String entitlementCode = reportTemplateDTO.getSettings().getEntitlementCode();
			List<AccountEntitlementItemDTO> accountEntitlementItemDTOs = ReportEntitlementService
					.findEntitlementItem(accountEntitlementDTO, entitlementCode, null);
			
			boolean isMaker = accountEntitlementItemDTOs.stream().anyMatch(item -> {
				List<String> roles = item.getRoles();
				if (roles == null) 
					return false;
				return roles.contains(property.getRoleNameMaker());
			});
			
			if (isMaker) {
				placeHolderValue = Constant.BOOLEAN_YES;
				log.debug("isMaker: {}, placeHolderValue: {}", isMaker, placeHolderValue);
			}
			else {
				placeHolderValue = Constant.BOOLEAN_NO;
				String viewSensitiveAction = property.getEntitlementActionViewSensitive();
				boolean isViewSensitive = accountEntitlementItemDTOs.stream()
						.anyMatch(item -> item.getActions() != null && item.getActions().contains(viewSensitiveAction));
				if (isViewSensitive)
					placeHolderValue = Constant.BOOLEAN_YES;
				log.debug("isViewSensitive: {}, viewSensitiveAction: {}, placeHolderValue: {}", isViewSensitive,
						viewSensitiveAction, placeHolderValue);
			}
		}
		
		return formatPlaceholderValue(placeHolderValue, prefixSuffix);
	}
	
	private String transformParametersOthers(String placeHolder, String[] prefixSuffix) {
		String placeHolderValue = null;
		switch (placeHolder) {
			case TemplateParameterPlaceholder.Constants.REFERENCE_NO:
				placeHolderValue = DateTimeFormatter.ofPattern("uuMMdd").format(LocalDate.now()) + 
						String.format("%06d", ThreadLocalRandom.current().nextInt(999999));
				break;
			case TemplateParameterPlaceholder.Constants.DATE_TIME:
				placeHolderValue = DateTimeFormatter.ofPattern("ddMMuuuuHHmmss").format(LocalDateTime.now());
				break;
			case TemplateParameterPlaceholder.Constants.DATE:
				placeHolderValue = DateTimeFormatter.ofPattern("ddMMuuuu").format(LocalDate.now());
				break;
			default:
				break;
		}
		
		return formatPlaceholderValue(placeHolderValue, prefixSuffix);
	}
	
	private String getJoinedAccountNo(List<CorporateAccountDetailVO> corporateAccountDetailVOs, String[] prefixSuffix) {
		List<String> accountNo = corporateAccountDetailVOs.stream()
				.map(o -> formatPlaceholderValue(o.getAccountNo(), prefixSuffix))
				.collect(Collectors.toList());
		return org.apache.commons.lang3.StringUtils.join(accountNo, RECORDS_SEPARATOR);
	}
	
	private String getDefaultPlaceholderValue(String key, String defaultValue) {
		String value = property.getPlaceholderDefaultValues().get(key);
		if (StringUtils.isEmpty(value))
			value = defaultValue;
		return value;
	}
	
	private String formatPlaceholderValue(String value, String[] prefixSuffix) {
		if (value == null || prefixSuffix == null)
			return value;
		
		// Oracle ID format (capital, no dash)
		String prefix = prefixSuffix[0].split(PLACEHOLDER_SEPARATOR)[0];
		if (prefix.contains(PLACEHOLDER_PREFIX_ORACLE_ID)) {
			value = value.replace("-", "").toUpperCase();
			prefix = prefix.replace(PLACEHOLDER_PREFIX_ORACLE_ID, "");
		}
		
		// Remove prefix
		prefix = prefix.replace(PARAMETER_PREFIX, "");
		
		// Wrap with quote if exists
		if (!StringUtils.isEmpty(prefixSuffix[0])) {
			value = org.apache.commons.lang3.StringUtils.wrap(value, prefix);
		}
		
		return value;
	}
	
	public static String getRequestMappingKey(@NotNull ReportTemplateSettingDTO reportTemplateSettingDTO,
			@NotNull TemplateParameterPlaceholder lookup) {
		Map<String, String> requestMapping = reportTemplateSettingDTO.getRequestMapping();
		
		String key = requestMapping.get(lookup.getValue());
		if (!StringUtils.isEmpty(key))
			return key;
		
		return lookup.getValue();
	}
	
	public static EntitlementClientType getBBOEntitlementType(EntitlementClientType entitlementClientType) {
    	if (entitlementClientType == null)
    		return EntitlementClientType.STAFF;
    	return entitlementClientType;
    }
	
	public static HttpHeaders buildHeaderValue(ReportResultDTO result) {
    	HttpHeaders header = new HttpHeaders();
		header.set("Access-Control-Expose-Headers", "report-status");
    	header.setCacheControl(CacheControl.noCache().getHeaderValue());
    	String name = result.getResultDetails() == null ? null : result.getResultDetails().get(RegularVaTemplate.FILE_NAME);
        if (result.getReportJobRequest() != null && RegularVaTemplate.find(result.getReportJobRequest().getTemplateKey()) != null) {
            header.setAccessControlExposeHeaders(List.of("report-status", "report-request-id"));
            header.setCacheControl(CacheControl.noStore().getHeaderValue());
        }
        if (name != null && name.matches("[0-9_]+Regular_Virtual_Account_[A-Za-z_]+_[0-9]+[.](pdf|csv)")) {
            header.setContentType(name.endsWith(".pdf") ? MediaType.APPLICATION_PDF : MediaType.parseMediaType("text/csv;charset=UTF-8"));
            header.setContentDisposition(ContentDisposition.attachment().filename(name).build());
            header.setAccessControlExposeHeaders(List.of("report-status", "Content-Disposition", "report-request-id"));
            header.setCacheControl(CacheControl.noStore().getHeaderValue());
        }
        header.set("report-result-id", result.getId().toString());
    	header.set("report-request-id", result.getRequestId().toString());
    	header.set("report-status", result.getStatus().getValue());
    	header.set("report-result-detail", 
    			(result.getResultDetails() != null) ? result.getResultDetails().toString(): "");
    	header.set("report-created-date", 
    			(result.getCreatedTime() != null) ? result.getCreatedTime().toString(): "");
    	header.set("report-updated-date", 
    			(result.getLastUpdatedTime() != null) ? result.getLastUpdatedTime().toString(): "");
    	header.set("report-version", String.valueOf(result.getVersion()));
    	
    	log.debug("buildHeaderValue, header: {}", header);
    	return header;
    }
	public boolean isSuperUser() {
		// init
		String loginId = null;
		SuperuserConfig superuserConfig = property.getSuperuser();
		String useJwtCustom = superuserConfig.getUseJwtCustom();

		// loginId
		if (useJwtCustom == null) {
			loginId = requestSynchronizationManager.getLoginId();
		}
		else {
			loginId = (String) requestSynchronizationManager.getCurrentRequestHeader().getJwtCustom().get(useJwtCustom);
		}

		// return
		log.trace("Using loginId:{}, names:{}, useJwtCustom:{}", loginId, superuserConfig.getNames(), useJwtCustom);
		return superuserConfig.getNames().contains(loginId);
	}

	public ReportResultDTO updateFailedResultAndSendNotification(ReportResultDTO reportResultDTO, ReportStatus reportStatus, ReportTemplateDTO reportTemplateDTO, Exception exception){
		if (!ReportStatus.isFailed(reportStatus))
			reportStatus = ReportStatus.FAILED_UNKNOWN;
		reportResultDTO.getResultDetails().put(ResultDetailKey.Constants.MESSAGE, exception.getMessage());
		reportResultDTO = reportResultCommandService.updateFailedResult(reportResultDTO, reportStatus,
				ExceptionUtils.getStackTrace(exception));
		try {
			reportNotificationService.sendGenerateReportFailedNotification(reportResultDTO, reportTemplateDTO);
		}
		catch (Exception e) {
			reportResultDTO = reportResultCommandService.updateFailedResult(reportResultDTO,
					ReportStatus.FAILED_NOTIFICATION, ExceptionUtils.getStackTrace(e));
		}
		resultCompleted(reportResultDTO);
		return reportResultDTO;
	}
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/ReportService.java`

````java
package com.ocbc.ms.report.service;

import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.cust.entitlement.sdk.model.account.AccountEntitlementDTO;
import com.ocbc.ms.cust.entitlement.sdk.model.user.UserAdditionalEntitlementDTO;
import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.*;
import com.ocbc.ms.report.model.dto.external.CorporateAccountDetailVO;
import com.ocbc.ms.report.model.enums.*;
import com.ocbc.ms.report.registry.ReportGeneratorRegistry;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
import com.ocbc.ms.report.service.command.ReportResultCommandService;
import com.ocbc.ms.report.service.id.generate_report.GenerateReportAsyncService;
import com.ocbc.ms.report.service.partitioner.PartitionerService;
import com.ocbc.ms.report.service.query.ReportTemplateService;
import com.ocbc.ms.utility.core.enums.StatusCode;
import jakarta.validation.Valid;
import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.util.Pair;
import org.springframework.stereotype.Service;
import org.springframework.validation.annotation.Validated;

import java.util.*;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

import static com.ocbc.ms.report.core.config.Constant.PARAM_START_TIME;

@Slf4j
@Validated
@Service
@AllArgsConstructor
public class ReportService implements IReportService {

	private  ReportServiceHelper helper;
	private  ReportAsyncService asyncService;
	private  ReportTemplateService templateService;
	private  PartitionerService partitionerService;
	private  ReportEntitlementService reportEntitlementService;
	private  ReportResultCommandService reportResultCommandService;
    private final Map<String, ITransactionReportService> transactionReportServiceMap;
    private final ReportGeneratorRegistry registry;
    private final RequestSynchronizationManager caller;

	private Map<UUID, Pair<CountDownLatch, ReportResultDTO>> reportResultMap;

	private final GenerateReportAsyncService generateReportAsyncService;

	public static final String ENTITLEMENT_TYPE_FILE_FORMAT = "FILE_FORMAT";
	public static final String X_SOURCE_COUNTRY = "x-source-country";
	@Override
	public ReportResultDTO registerSync(@Valid ReportRequestDTO request, String partitionerName,
			EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
            return generateReportSync(request, null, entitlementClientType);
        }
		log.debug("triggerType: SYNC, request: {}, partitionerName: {}, entitlementClientType: {}", 
				request, partitionerName, entitlementClientType);

		// init
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.SYNC, entitlementClientType);
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, false);
		jobMessageDTO = jobMessageDTOs.get(0); // sync only 1 partition
		initResult(jobMessageDTO.getReportRequestDTO()); // store partitioned request

		// process
		asyncService.executeSync(jobMessageDTO); // always single for sync, result is ignored
		return awaitResult(jobMessageDTO, helper.getEffectiveResourceTimeout(request));
	}

	@Override
	public ReportResultDTO registerAsyncWait(@Valid ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
            return generateReportAsyncWait(request, null, entitlementClientType);
        }
		log.debug("ReportTriggerType.ASYNC_WAIT request: {}, partitionerName: {}, entitlementClientType: {}", 
				request, partitionerName, entitlementClientType);

		// init
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.ASYNC_WAIT, entitlementClientType);
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, true);

		// process single async-wait
		if (jobMessageDTOs.size() == 1) {
			jobMessageDTO = jobMessageDTOs.get(0);
			initResult(jobMessageDTO.getReportRequestDTO()); // store request

			asyncService.executeAsync(jobMessageDTO);
			return awaitResult(jobMessageDTO, helper.getEffectiveTimeout(jobMessageDTO));
		}

		// Partitioned request, force trigger as async
		ReportResultDTO response = null;
		for (JobMessageDTO job : jobMessageDTOs) {
			job.getReportRequestDTO().setTriggerType(ReportTriggerType.ASYNC);
			response = initResult(job.getReportRequestDTO()).getSecond();
			asyncService.executeAsync(job);
		}
		return response; // return last partitioned data
	}

	@Override
	public ReportResultDTO registerAsync(@Valid ReportRequestDTO request, String partitionerName,
			EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
            return generateReportAsync(request, null, entitlementClientType);
        }
		log.debug("ReportTriggerType.ASYNC request: {}, partitionerName: {}, entitlementClientType: {}", 
				request, partitionerName, entitlementClientType);

		// init
		ReportResultDTO response = null;
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.ASYNC, entitlementClientType);
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, true);
		for (JobMessageDTO job : jobMessageDTOs) {
			response = initResult(job.getReportRequestDTO()).getSecond();
			asyncService.executeAsync(job);
		}
		return response; // return last partitioned data
	}

    @Override
    public ReportResultDTO generateReport(@Valid ReportRequestDTO request) {
        log.debug("Start generate: reportCode - {}", request.getTemplateKey());

        String beanName = request.getTemplateKey();
        if (RegularVaTemplate.find(beanName) != null) {
            return generateReportSync(request, null, EntitlementClientType.CUSTOMER);
        }
        ITransactionReportService service = transactionReportServiceMap.get(beanName);
        if (Objects.isNull(service)) {
            IReportGenerator generator = registry.getGenerator(beanName);
            if (Objects.isNull(generator)) {
                throw new IllegalArgumentException("No report transaction service found for type: " + request.getTemplateKey());
            }
            return generator.generate(request);
        }
        return service.generateReport(request);
    }

	@Override
	public ReportResultDTO generateReportAsyncWait(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
		log.debug("Start generate ASYNC_WAIT: request - {}", request);

		// init
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.ASYNC_WAIT, entitlementClientType);
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, true);
		//WIP : partitioned request , trigger as async

		// process single async-wait
		jobMessageDTO = jobMessageDTOs.getFirst();
		initResult(jobMessageDTO.getReportRequestDTO()); // store request

        try {
            long timeout = helper.getEffectiveTimeout(jobMessageDTO);
            generateReportAsyncService.executeAsync(jobMessageDTO);
            return awaitResult(jobMessageDTO, timeout);
        } catch (RuntimeException e) {
            reportResultMap.remove(jobMessageDTO.getReportRequestDTO().getId());
            throw e;
        }
	}

	@Override
	public ReportResultDTO generateReportAsync(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
		ReportResultDTO response = null;
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.ASYNC, entitlementClientType);
		//WIP need to create partition model for creating report
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, true);
		for (JobMessageDTO job : jobMessageDTOs) {
			response = initResult(job.getReportRequestDTO()).getSecond();
			generateReportAsyncService.executeAsync(job);
		}
		return response;
	}

	@Override
	public ReportResultDTO generateReportSync(ReportRequestDTO request, String partitionerName, EntitlementClientType entitlementClientType) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) partitionerName = null;
		log.info("triggerType: SYNC, request: {}, partitionerName: {}, entitlementClientType: {}",
				request, partitionerName, entitlementClientType);

		// init
		JobMessageDTO jobMessageDTO = initRequest(request, ReportTriggerType.SYNC, entitlementClientType);
		List<JobMessageDTO> jobMessageDTOs = partitionerService.execute(jobMessageDTO, partitionerName, false);
		jobMessageDTO = jobMessageDTOs.getFirst(); // sync only 1 partition
		initResult(jobMessageDTO.getReportRequestDTO()); // store partitioned request

		// process
        if (RegularVaTemplate.find(request.getTemplateKey()) != null) {
            var result = generateReportAsyncService.executeSync(jobMessageDTO);
            if (result.getStatus() != ReportStatus.SUCCESS || result.getResult() == null) {
                throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA generation failed");
            }
            return result;
        }
		generateReportAsyncService.executeSync(jobMessageDTO); // always single for sync, result is ignored
		return awaitResult(jobMessageDTO, helper.getEffectiveResourceTimeout(request));
	}

	private JobMessageDTO initRequest(ReportRequestDTO request, ReportTriggerType triggerType,
			EntitlementClientType entitlementClientType) {

		// init
		RegularVaTemplate va = RegularVaTemplate.find(request.getTemplateKey());
        if (va != null) {
            va.prepare(request, caller, entitlementClientType);
            entitlementClientType = EntitlementClientType.CUSTOMER;
        }
        Map<String, String> reportParameters = request.getParameters();
		ReportTemplateDTO reportTemplateDTO = templateService.getReportTemplateIdOrCode(request.getTemplateKey());
		ReportTemplateSettingDTO templateSettingDTO = reportTemplateDTO.getSettings();
		String entitlementCode = templateSettingDTO.getEntitlementCode();
        if (va == null && ("ADMRPTC010".equals(reportTemplateDTO.getCode()) || "ADMRPTC011".equals(reportTemplateDTO.getCode()))) {
            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Select a Regular VA format from the report list");
        }
        if (va != null && (!va.code.equals(reportTemplateDTO.getCode()) || !va.code.equals(entitlementCode)
                || templateSettingDTO.getFileUploadRequestDTO() == null
                || !(va.pdf ? "application/pdf" : "text/csv").equals(templateSettingDTO.getFileUploadRequestDTO().getMimeType()))) {
            throw new GenericBadException(ReportErrorCode.MISSING_CONFIGURATION, "Invalid Regular VA template settings");
        }
		UUID fileFormatId = templateSettingDTO.getFileFormatId();
		String accountCheckFlag = templateSettingDTO.getAccountCheck();
		String accountTokenId = ReportServiceHelper.getRequestAccountTokenId(reportTemplateDTO, request);

		List<CorporateAccountDetailVO> corporateAccountDetailVOs = reportEntitlementService
				.retrieveAccounts(accountTokenId, reportTemplateDTO);

		// System Parameters / transformation
		reportParameters.put(PARAM_START_TIME, String.valueOf(System.nanoTime()));
		request.setParameters(reportParameters);
		request.setTriggerType(triggerType);
		if (request.getTriggerChannel() == null)
			request.setTriggerChannel(ReportTriggerChannel.CFO);

        if (va != null) helper.getEffectiveTimeout(JobMessageDTO.builder()
                .reportTemplateDTO(reportTemplateDTO).reportRequestDTO(request).build());

		// Super User is always entitled
		if (helper.isSuperUser()) {
			log.debug("True. SuperUser Entitled");
			return  JobMessageDTO.builder()
					.reportRequestDTO(request)
					.reportTemplateDTO(reportTemplateDTO)
					.entitlementClientType(entitlementClientType)
					.corporateAccountDetailVOs(corporateAccountDetailVOs)
					.accountFlag(ReportServiceHelper.ALL_ACCOUNT.equals(accountTokenId) ? ReportServiceHelper.ALL_ACCOUNT : null)
					.build();
		}

		AccountEntitlementDTO accountEntitlementDTO = reportEntitlementService.getWorkflowUserEntitlement(
				entitlementClientType,
				Objects.isNull(entitlementCode) ? null : Collections.singletonList(entitlementCode));

		UserAdditionalEntitlementDTO userAdditionalEntitlementDTO = reportEntitlementService.getEntitlementFileFormat(
				entitlementClientType, Objects.isNull(fileFormatId) ? null : Collections.singletonList(fileFormatId));

		// validate entitlement
		EntitlementValidationDTO entitlementValidationDTO = reportEntitlementService.validateEntitlement(
				accountEntitlementDTO, entitlementCode, corporateAccountDetailVOs, accountTokenId, accountCheckFlag,
				userAdditionalEntitlementDTO, fileFormatId);
		log.debug("Validate generate reportTemplate.id:{}, result:{}", reportTemplateDTO.getId(), entitlementValidationDTO);
		if (!EntitlementValue.VALID.equals(entitlementValidationDTO.getEntitlementValue())) {
			throw new GenericBadException(ReportErrorCode.NOT_ALLOWED, entitlementValidationDTO.toString());
		}

		return  JobMessageDTO.builder()
				.reportRequestDTO(request)
				.reportTemplateDTO(reportTemplateDTO)
				.corporateAccountDetailVOs(corporateAccountDetailVOs)
				.accountEntitlementDTO(accountEntitlementDTO)
				.entitlementClientType(entitlementClientType)
				.accountFlag(ReportServiceHelper.ALL_ACCOUNT.equals(accountTokenId) ? ReportServiceHelper.ALL_ACCOUNT : null)
				.build();
	}

	private Pair<CountDownLatch, ReportResultDTO> initResult(ReportRequestDTO request) {
		// save to DB
		ReportResultDTO reportResultDTO = ReportResultDTO.builder()
				.requestId(request.getId())
				.reportJobRequest(RegularVaTemplate.find(request.getTemplateKey()) == null ? request
                        : request.toBuilder().headers(Collections.emptyMap()).build())
				.build();
		reportResultDTO.setStatusCode(StatusCode.ACTIVE);
		reportResultDTO = reportResultCommandService.save(reportResultDTO);

		// add to resultMap
		Pair<CountDownLatch, ReportResultDTO> resultPair = Pair.of(new CountDownLatch(1), reportResultDTO);
		if (!ReportTriggerType.ASYNC.equals(request.getTriggerType())
                && !(request.getTriggerType() == ReportTriggerType.SYNC && RegularVaTemplate.find(request.getTemplateKey()) != null)) {
			reportResultMap.put(request.getId(), resultPair); // put in map for async process
		}
		return resultPair;
	}

	private ReportResultDTO awaitResult(JobMessageDTO jobMessageDTO, long timeout) {
		// init
		boolean completed = false;
		ReportRequestDTO reportRequestDTO = jobMessageDTO.getReportRequestDTO();
		UUID requestId = reportRequestDTO.getId();
		Pair<CountDownLatch, ReportResultDTO> resultPair = reportResultMap.get(requestId);

		// await
		try {
			completed = resultPair.getFirst().await(timeout, TimeUnit.SECONDS);
		}
		catch (InterruptedException e) {
			log.error("Interupted exception. ", e);
			Thread.currentThread().interrupt();
		}
		log.debug("await latched, requestId: {}, completed: {}", requestId, completed);

        if (RegularVaTemplate.find(reportRequestDTO.getTemplateKey()) != null) {
            resultPair = reportResultMap.remove(requestId);
        } else {
            if (completed) resultPair = reportResultMap.get(requestId);
            reportResultMap.remove(requestId);
        }

		// return as failed if generation not success
		ReportResultDTO reportResultDTO = resultPair.getSecond();
		if (ReportStatus.isFailed(reportResultDTO.getStatus())) {
			Map<String, String> reportResultDetails = reportResultDTO.getResultDetails();
			throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR,
					"Report triggering failed, requestId: " + requestId + 
					", resultId: " + reportResultDTO.getId() + 
					", status-code: " + reportResultDetails.get(ResultDetailKey.Constants.STATUS_CODE) +
					", message: " + reportResultDetails.get(ResultDetailKey.Constants.MESSAGE));
		}

		// return normal result
		log.debug("triggerType: {}, requestId: {}, result: {}", requestId, reportRequestDTO.getTriggerType(), resultPair);
		return reportResultDTO; // use response from map
	}


}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaClient.java`

````java
package com.ocbc.ms.report.service.id;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.enums.ReportErrorCode;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.*;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClientException;
import org.springframework.web.client.RestTemplate;

import java.math.BigDecimal;
import java.util.List;
import java.util.Map;
import java.util.UUID;

@Service
public class RegularVaClient {
    private final RestTemplate http;
    private final String url;
    private final String downloadUrl;

    public RegularVaClient(RestTemplate restTemplateClient,
            @Value("${report.regular-va.base-url:http://ms-virtual-account-detail-corp:8080}") String baseUrl,
            @Value("${report.regular-va.download-url:${ms.host.filerepository:}/v2/files/content}") String downloadUrl) {
        this.downloadUrl = downloadUrl;
        this.http = restTemplateClient;
        this.url = baseUrl.replaceAll("/+$", "") + "/v1/mva/report/";
    }

    @JsonIgnoreProperties(ignoreUnknown = true)
    record Response<T>(String status, List<T> data) {}
    public record Company(String code, String label) {}
    record Filter(String company, String fromDate, String toDate) {}
    record Member(String company, String memberCode, String memberName, String period, BigDecimal amount,
                  String submitted, String customerType) {}

    public List<Company> companies(Map<String, String> headers) {
        return post("company-code/list", Map.of(), headers, new ParameterizedTypeReference<Response<Company>>() {});
    }

    public byte[] download(String fileId, boolean pdf, Map<String, String> source) {
        HttpHeaders headers = new HttpHeaders();
        RegularVaTemplate.forward(source).forEach(headers::set);
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setAccept(List.of(MediaType.APPLICATION_OCTET_STREAM));
        try {
            var result = http.postForEntity(downloadUrl, new HttpEntity<>(Map.of("id", UUID.fromString(fileId)), headers),
                    byte[].class);
            byte[] data = result.getBody();
            if (result.getStatusCode().is2xxSuccessful() && data != null && data.length >= 4
                    && (pdf ? data[0] == '%' && data[1] == 'P' && data[2] == 'D' && data[3] == 'F'
                            : data[0] == '"' && data[1] == '"' && data[2] == '\r' && data[3] == '\n')) {
                return data;
            }
        } catch (RestClientException | IllegalArgumentException e) {
            throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA file unavailable");
        }
        throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Invalid Regular VA file");
    }

    List<RegularVaHistoryReport.Row> history(ReportRequestDTO request) {
        return post("regular/transaction-history", filter(request), request.getHeaders(),
                new ParameterizedTypeReference<Response<RegularVaHistoryReport.Row>>() {});
    }

    List<Member> members(ReportRequestDTO request) {
        return post("regular/member-summary", filter(request), request.getHeaders(),
                new ParameterizedTypeReference<Response<Member>>() {});
    }

    private Filter filter(ReportRequestDTO request) {
        var params = request.getParameters();
        return new Filter(params.get("P_VA_CODE"), params.get("P_FROM_DATE"), params.get("P_TO_DATE"));
    }

    private <T> List<T> post(String path, Object body, Map<String, String> source,
                              ParameterizedTypeReference<Response<T>> type) {
        HttpHeaders headers = new HttpHeaders();
        RegularVaTemplate.forward(source).forEach(headers::set);
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setAccept(List.of(MediaType.APPLICATION_JSON));
        try {
            var result = http.exchange(url + path, HttpMethod.POST, new HttpEntity<>(body, headers), type);
            var response = result.getBody();
            if (result.getStatusCode().is2xxSuccessful() && response != null && "SUCCESS".equals(response.status())
                    && response.data() != null) return List.copyOf(response.data());
        } catch (RestClientException e) {
            // Do not propagate response bodies or request headers to report status and notifications.
            throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA data unavailable");
        }
        throw new GenericBadException(ReportErrorCode.CLIENT_CALL_ERROR, "Regular VA data request rejected");
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaHistoryReport.java`

````java
package com.ocbc.ms.report.service.id;

import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
import com.opencsv.CSVWriter;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

import java.io.IOException;
import java.io.StringWriter;
import java.io.UncheckedIOException;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.text.DecimalFormat;
import java.text.DecimalFormatSymbols;
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.util.*;

@Service
@RequiredArgsConstructor
public class RegularVaHistoryReport {
    static final List<String> HISTORY = List.of("Transaction Date", "Channel", "Transaction Type",
            "VA Number", "Member Name", "Remark 1", "Remark 2", "Remark 3", "Amount");
    static final List<String> MEMBERS = List.of("Company Code", "#", "Member Code", "Member Name", "Period",
            "Amount", "Last Upload Date", "Last Upload Time", "Customer Type");
    static final ZoneId JAKARTA = ZoneId.of("Asia/Jakarta");
    private static final DateTimeFormatter DATE = DateTimeFormatter.ofPattern("dd MMM yyyy", Locale.ENGLISH);
    private static final DateTimeFormatter TIME = DateTimeFormatter.ofPattern("HH:mm:ss");
    private final RequestSynchronizationManager caller;
    private final RegularVaClient client;

    public record Row(String date, String channel, String transactionType, String vaNumber, String memberName,
                      String remark1, String remark2, String remark3, BigDecimal amount) {}

    public ReportResultDTO render(ReportRequestDTO request, RegularVaTemplate template) {
        if (RegularVaTemplate.find(request.getTemplateKey()) != template || request.getData() != null) {
            throw new IllegalArgumentException("Regular VA requires a registered template and server-side data");
        }
        var params = request.getParameters();
        ZonedDateTime printed = ZonedDateTime.now(JAKARTA);
        var headers = template.member() ? MEMBERS : HISTORY;
        var rows = template.member() ? memberRows(client.members(request)) : historyRows(client.history(request));
        byte[] file = template.pdf ? RegularVaPdf.create(headers, rows, template.member(), params.get("printedBy"), printed)
                : csv(headers, rows, template.member());
        String name = printed.format(DateTimeFormatter.ofPattern("ddMMuuuu")) + "_" + params.get("P_VA_CODE")
                + "_Regular_Virtual_Account_" + (template.member() ? "Member_Summary_" : "Transaction_History_")
                + printed.format(DateTimeFormatter.ofPattern("ddMMuuuuHHmmss")) + (template.pdf ? ".pdf" : ".csv");
        var result = ReportResultDTO.builder().id(request.getId()).requestId(request.getId()).fileName(name)
                .status(ReportStatus.SUCCESS).result(file).build();
        result.getResultDetails().put(RegularVaTemplate.FILE_NAME, name);
        return result;
    }

    private static String text(String value) {
        return Objects.toString(value, "");
    }

    private static DecimalFormat money() {
        return new DecimalFormat("#,##0.00", DecimalFormatSymbols.getInstance(Locale.ENGLISH));
    }

    static List<List<String>> historyRows(List<Row> data) {
        var money = money();
        return data.stream().map(row -> List.of(dateTime(row.date(), true)[0], text(row.channel()),
                text(row.transactionType()), text(row.vaNumber()), text(row.memberName()), text(row.remark1()),
                text(row.remark2()), text(row.remark3()), row.amount() == null ? "" : money.format(row.amount()))).toList();
    }

    static List<List<String>> memberRows(List<RegularVaClient.Member> data) {
        var money = money();
        List<List<String>> rows = new ArrayList<>(data.size());
        for (var member : data) {
            var uploaded = dateTime(member.submitted(), false);
            rows.add(List.of(member.company(), Integer.toString(rows.size() + 1), member.memberCode(),
                    text(member.memberName()), text(member.period()), member.amount() == null ? "" : money.format(member.amount()),
                    uploaded[0], uploaded[1], text(member.customerType())));
        }
        return rows;
    }

    static String[] dateTime(String raw, boolean required) {
        String value = text(raw).strip();
        if (!value.isEmpty()) {
            String iso = value.replace(' ', 'T');
            try {
                var timestamp = OffsetDateTime.parse(iso).atZoneSameInstant(JAKARTA);
                return new String[]{DATE.format(timestamp), TIME.format(timestamp)};
            } catch (DateTimeException ignored) {
                // DDVDBT also supplies local timestamps without an offset.
            }
            for (var format : List.of(DateTimeFormatter.ISO_LOCAL_DATE_TIME,
                    DateTimeFormatter.ofPattern("uuuuMMddHHmmss"), DateTimeFormatter.ofPattern("dd-MM-uuuu HH:mm:ss"),
                    DateTimeFormatter.ofPattern("uuuu-MM-dd-HH.mm.ss[.SSSSSS]"))) {
                try {
                    var timestamp = LocalDateTime.parse(format == DateTimeFormatter.ISO_LOCAL_DATE_TIME ? iso : value, format);
                    return new String[]{DATE.format(timestamp), TIME.format(timestamp)};
                } catch (DateTimeException ignored) {
                    // Try the next supported provider representation.
                }
            }
            if (!required && value.matches("[0-9]{2}:?[0-9]{2}:?[0-9]{2}")) {
                try {
                    return new String[]{"", TIME.format(LocalTime.parse(value.replace(":", ""),
                            DateTimeFormatter.ofPattern("HHmmss")))};
                } catch (DateTimeException ignored) {
                    return new String[]{"", ""};
                }
            }
            try {
                return new String[]{DATE.format(LocalDate.parse(value)), ""};
            } catch (DateTimeException ignored) {
                // An unknown value cannot be used as the transaction date.
            }
        }
        if (required) throw new IllegalArgumentException("Invalid VA transaction date");
        return new String[]{"", ""};
    }

    // Retain the internal history rendering API. Customer downloads always load their own data.
    public byte[] pdf(List<Row> data) {
        return RegularVaPdf.create(HISTORY, historyRows(data), false, caller.getLoginId(), ZonedDateTime.now(JAKARTA));
    }

    public byte[] csv(List<Row> data) {
        return csv(HISTORY, historyRows(data), false);
    }

    static byte[] csv(List<String> headers, List<List<String>> rows, boolean members) {
        StringWriter output = new StringWriter();
        try (CSVWriter writer = new CSVWriter(output, CSVWriter.DEFAULT_SEPARATOR, CSVWriter.DEFAULT_QUOTE_CHARACTER,
                CSVWriter.DEFAULT_ESCAPE_CHARACTER, "\r\n")) {
            writer.writeNext(new String[]{""});
            writer.writeNext(headers.toArray(String[]::new));
            for (List<String> row : rows) {
                String[] cells = row.toArray(String[]::new);
                for (int i = 0; i < cells.length; i++) {
                    if (i == (members ? 5 : 8)) continue;
                    if (members && i == 2 || cells[i].stripLeading().matches("(?s)^[=+@-].*")) cells[i] = "'" + cells[i];
                }
                writer.writeNext(cells);
            }
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
        return output.toString().getBytes(StandardCharsets.UTF_8);
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaPdf.java`

````java
package com.ocbc.ms.report.service.id;

import com.itextpdf.io.font.constants.StandardFonts;
import com.itextpdf.io.image.ImageDataFactory;
import com.itextpdf.kernel.colors.ColorConstants;
import com.itextpdf.kernel.colors.DeviceGray;
import com.itextpdf.kernel.font.PdfFont;
import com.itextpdf.kernel.font.PdfFontFactory;
import com.itextpdf.kernel.geom.PageSize;
import com.itextpdf.kernel.geom.Rectangle;
import com.itextpdf.kernel.pdf.PdfDocument;
import com.itextpdf.kernel.pdf.PdfWriter;
import com.itextpdf.kernel.pdf.canvas.PdfCanvas;
import com.itextpdf.layout.Document;
import com.itextpdf.layout.borders.Border;
import com.itextpdf.layout.borders.SolidBorder;
import com.itextpdf.layout.element.Cell;
import com.itextpdf.layout.element.Paragraph;
import com.itextpdf.layout.element.Table;
import com.itextpdf.layout.properties.TextAlignment;
import com.itextpdf.layout.properties.UnitValue;
import com.itextpdf.layout.properties.VerticalAlignment;
import org.springframework.core.io.ClassPathResource;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;
import java.util.Locale;

final class RegularVaPdf {
    private static final DateTimeFormatter PRINTED = DateTimeFormatter.ofPattern("dd-MMM-yyyy hh:mm:ss a", Locale.ENGLISH);

    private RegularVaPdf() {}

    static byte[] create(List<String> headers, List<List<String>> rows, boolean members, String user, ZonedDateTime now) {
        ByteArrayOutputStream bytes = new ByteArrayOutputStream();
        var size = PageSize.A4.rotate();
        try (var logoFile = new ClassPathResource("ocbc_main_logo.png").getInputStream();
             var pdf = new PdfDocument(new PdfWriter(bytes));
             var document = new Document(pdf, size, false)) {
            var logo = ImageDataFactory.create(logoFile.readAllBytes());
            var bold = PdfFontFactory.createFont(StandardFonts.HELVETICA_BOLD);
            var footer = PdfFontFactory.createFont(StandardFonts.HELVETICA_BOLDOBLIQUE);
            document.setMargins(88, 36, 100, 36);
            document.setFont(PdfFontFactory.createFont(StandardFonts.HELVETICA));
            float[] widths = members ? new float[]{120, 30, 80, 90, 90, 90, 90, 90, 90}
                    : new float[]{55, 95, 80, 90, 90, 90, 90, 90, 90};
            Table table = new Table(UnitValue.createPercentArray(widths)).useAllAvailableWidth().setFixedLayout();
            table.setBorder(new SolidBorder(0.7f));
            for (String header : headers) {
                table.addHeaderCell(cell(header, 31).setFont(bold).setFontColor(ColorConstants.WHITE)
                        .setBackgroundColor(ColorConstants.RED).setTextAlignment(TextAlignment.CENTER)
                        .setBorderBottom(new SolidBorder(ColorConstants.BLACK, 0.7f)));
            }
            for (int index = 0; index < rows.size(); index++) {
                List<String> row = rows.get(index);
                for (int col = 0; col < row.size(); col++) {
                    Cell cell = cell(row.get(col), 37);
                    if (index % 2 == 1) cell.setBackgroundColor(new DeviceGray(0.8f));
                    if (members && col == 1) cell.setTextAlignment(TextAlignment.CENTER);
                    if (!members && col == 8) cell.setTextAlignment(TextAlignment.RIGHT);
                    table.addCell(cell);
                }
            }
            // iText suppresses empty header-only tables. Keep the template even for zero results.
            if (rows.isEmpty()) table.addCell(new Cell(1, headers.size()).setBorder(Border.NO_BORDER).setPadding(0));
            document.add(table);
            String title = "VIRTUAL ACCOUNT " + (members ? "MEMBER" : "TRANSACTION") + " SUMMARY REPORT";
            pdf.getDocumentInfo().setTitle(title);
            int pages = pdf.getNumberOfPages();
            for (int i = 1; i <= pages; i++) {
                var page = pdf.getPage(i);
                var canvas = new PdfCanvas(page.newContentStreamAfter(), page.getResources(), pdf);
                canvas.addImageFittedIntoRectangle(logo, new Rectangle(36, size.getHeight() - 73, 118, 32), false);
                center(canvas, bold, title, size.getHeight() - 57, size.getWidth());
                if (members) center(canvas, bold, "as of " + now.toLocalDate(), size.getHeight() - 77, size.getWidth());
                canvas.setLineWidth(0.7f).rectangle(36, 55, size.getWidth() - 72, 35).stroke();
                text(canvas, footer, 8, 47, 79, "Printed By :");
                text(canvas, footer, 8, 106, 79, user);
                text(canvas, footer, 8, 47, 64, "Printed On :");
                text(canvas, footer, 8, 106, 64, PRINTED.format(now));
                text(canvas, footer, 8, size.getWidth() - 120, 69, i + "     of     " + pages);
                text(canvas, footer, 8, 36, 43, "This is computer-generated and does not require Bank's signature.");
                canvas.release();
            }
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
        return bytes.toByteArray();
    }

    private static Cell cell(String value, float height) {
        return new Cell().setMinHeight(height).setPadding(4).setFontSize(8).setVerticalAlignment(VerticalAlignment.MIDDLE)
                .setBorder(Border.NO_BORDER).setBorderLeft(new SolidBorder(ColorConstants.BLACK, 0.7f))
                .add(new Paragraph(value).setMargin(0).setMultipliedLeading(1.1f));
    }

    private static void center(PdfCanvas canvas, PdfFont font, String title, float y, float width) {
        text(canvas, font, 12, (width - font.getWidth(title, 12)) / 2, y, title);
    }

    private static void text(PdfCanvas canvas, PdfFont font, float size, float x, float y, String value) {
        canvas.beginText().setFontAndSize(font, size).moveText(x, y).showText(value).endText();
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/RegularVaTemplate.java`

````java
package com.ocbc.ms.report.service.id;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.enums.*;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;

import java.util.*;

import static org.springframework.util.StringUtils.hasText;

// V2.00 has two rows per customer code. Resolve the format-specific ID before the template cache lookup.
public enum RegularVaTemplate {
    HISTORY_PDF("518e1d2c-7f8c-4e63-bdd5-f3e9d1bc2d27", "ADMRPTC010", true),
    HISTORY_CSV("09dcf220-c3a7-4fd7-881b-50d686cad35b", "ADMRPTC010", false),
    MEMBER_PDF("29a03fec-b853-40fc-b9da-0dfafb71d039", "ADMRPTC011", true),
    MEMBER_CSV("dac598f6-7576-45b0-a689-764eb6a12edd", "ADMRPTC011", false);

    public static final String FILE_ID = "regularVaFileId";
    public static final String FILE_NAME = "regularVaFileName";
    public final String id;
    public final String code;
    public final boolean pdf;

    RegularVaTemplate(String id, String code, boolean pdf) {
        this.id = id;
        this.code = code;
        this.pdf = pdf;
    }

    public boolean member() {
        return code.equals("ADMRPTC011");
    }

    // Customer template codes and File Repository transaction file types have separate catalogs.
    public String repositoryType() {
        return member() ? "ADMRPT011" : "ADMRPT010";
    }

    public static RegularVaTemplate find(String key) {
        for (var template : values()) {
            if (template.id.equalsIgnoreCase(key)) return template;
        }
        return null;
    }

    // Legacy Elixir reports in other countries use the same aliases.
    public static String customerKey(String key, Map<String, String> headers) {
        for (var template : values()) {
            if ((template.code + (template.pdf ? "_PDF" : "_CSV")).equals(key)
                    && "ID".equals(forward(headers).get(RequestHeader.X_SOURCE_COUNTRY))) return template.id;
        }
        return key;
    }

    public static Map<String, String> forward(Map<String, String> headers) {
        Map<String, String> result = new TreeMap<>(String.CASE_INSENSITIVE_ORDER);
        Set<String> allowed = Set.of(RequestHeader.X_SOURCE_COUNTRY, RequestHeader.X_SOURCE_ID,
                RequestHeader.X_SOURCE_DATE_TIME, RequestHeader.X_CORRELATION_ID, RequestHeader.X_ACC_JWT,
                "x-external-id", "authorization", "accept-language");
        headers.forEach((key, value) -> {
            if (allowed.stream().anyMatch(key::equalsIgnoreCase)) result.put(key, value);
        });
        return result;
    }

    public void prepare(ReportRequestDTO request, RequestSynchronizationManager caller, EntitlementClientType client) {
        if (client == EntitlementClientType.STAFF || request.getTriggerChannel() != ReportTriggerChannel.CFO
                || caller.getCurrentRequestHeader() == null || !"ID".equals(caller.getCurrentRequestHeader().getSourceCountry())
                || !hasText(caller.getLoginId()) || !hasText(caller.getCurrentOrgId()) || caller.getCurrentUserUUID() == null) {
            throw new GenericBadException(ReportErrorCode.NOT_ALLOWED, "Customer VA report access required");
        }
        var input = request.getParameters();
        String company = input == null ? null : input.get("P_VA_CODE");
        if (company == null || !company.matches("[0-9]{1,19}") || request.getData() != null
                || member() && (hasText(input.get("P_FROM_DATE")) || hasText(input.get("P_TO_DATE")))) {
            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Invalid Regular VA report filters");
        }
        Map<String, String> filters = new HashMap<>();
        filters.put("P_VA_CODE", company);
        if (!member()) {
            for (String key : List.of("P_FROM_DATE", "P_TO_DATE")) {
                if (hasText(input.get(key))) filters.put(key, input.get(key));
            }
        }
        filters.put("printedBy", caller.getLoginId());
        filters.put("vaOrg", caller.getCurrentOrgId());
        filters.put("vaOwner", caller.getCurrentUserUUID().toString());
        filters.put("vaCreated", java.time.LocalDate.now(RegularVaHistoryReport.JAKARTA).toString());
        request.setParameters(filters);
        if (request.getResultTimeout() != null && request.getResultTimeout() < 1) {
            throw new GenericBadException(ReportErrorCode.INVALID_INPUT, "Invalid report timeout");
        }
        request.setHeaders(forward(request.getHeaders()));
        request.setId(UUID.randomUUID());
        request.setFileUploadRequestDTO(null);
        request.setTemplateKey(id);
    }

    public static void checkOwner(ReportRequestDTO request, RequestSynchronizationManager caller) {
        if (request == null || find(request.getTemplateKey()) == null) return;
        Map<String, String> filters = request.getParameters();
        if (filters == null || !hasText(caller.getCurrentOrgId()) || caller.getCurrentUserUUID() == null
                || !caller.getCurrentOrgId().equals(filters.get("vaOrg"))
                || !caller.getCurrentUserUUID().toString().equals(filters.get("vaOwner"))) {
            throw new GenericBadException(ReportErrorCode.NOT_ALLOWED, "Report belongs to another user");
        }
        if (!hasText(filters.get("vaCreated")) || java.time.LocalDate.parse(filters.get("vaCreated"))
                .isBefore(java.time.LocalDate.now(RegularVaHistoryReport.JAKARTA).minusYears(1))) {
            throw new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND, "Regular VA report expired");
        }
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportAsyncService.java`

````java
package com.ocbc.ms.report.service.id.generate_report;

import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.*;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.report.service.command.ReportResultCommandService;
import com.ocbc.ms.report.service.query.ReportTemplateService;
import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;

import java.util.UUID;
import java.util.concurrent.CompletableFuture;

@Slf4j
@Component
@AllArgsConstructor
public class GenerateReportAsyncService {
	private ReportTemplateService templateService;
	private ReportResultCommandService reportResultCommandService;
	private ReportServiceHelper helper;
	private GenerateReportService generateReportService;

	public ReportResultDTO executeSync(JobMessageDTO jobMessageDTO) {
		return execute(jobMessageDTO);
	}
	
	@Async
	public CompletableFuture<ReportResultDTO> executeAsync(JobMessageDTO jobMessageDTO) {
		ReportResultDTO result = execute(jobMessageDTO);
		return CompletableFuture.completedFuture(result);
	}
	
	private ReportResultDTO execute(JobMessageDTO jobMessageDTO) {
		log.debug("execute, jobMessageDTO: {}", jobMessageDTO);
		
		// init
		ReportRequestDTO request = jobMessageDTO.getReportRequestDTO(); 
		ReportResultDTO engineResult = null;
		UUID requestId = request.getId();
		ReportTemplateDTO reportTemplateDTO = null;
		ReportEngineDTO reportEngineDTO = null;
		
		// execute engine
		ReportResultDTO reportResultDTO = reportResultCommandService.findByRequestId(requestId);
		try {
			// prepare
			reportTemplateDTO = templateService.getReportTemplateIdOrCode(request.getTemplateKey());						
			jobMessageDTO.setReportTemplateDTO(reportTemplateDTO);

			// trigger
			ReportStatus status = ReportStatus.TRIGGERING;
			reportResultDTO.setStatus(status);
			reportResultDTO = reportResultCommandService.save(reportResultDTO);			
			jobMessageDTO.setStatus(status.getValue());
			jobMessageDTO.setReportResultDTO(reportResultDTO);
			engineResult = generateReportService.generateReport(jobMessageDTO);

			// result
			log.debug("execute threadName: {}, threadId: {}, engineResult: {}",
					Thread.currentThread().getName(), Thread.currentThread().threadId(), engineResult);
			return reportResultCommandService.updateResult(reportResultDTO, engineResult.getStatus(), engineResult.getResult(),
					engineResult.getResultDetails());
		}
		catch (Exception e) {
			// log
			log.error("Failed triggering engine reportTemplateDTO: {}, reportEngineDTO: {}, reportResultDTO: {}, engineResult: {}, e: {}", 
					reportTemplateDTO, reportEngineDTO, reportResultDTO, engineResult, e.getMessage());
			ReportStatus reportStatus = reportResultDTO.getStatus();
            if (jobMessageDTO.getReportResultDTO() != null
                    && jobMessageDTO.getReportResultDTO().getStatus() == ReportStatus.FAILED_FILE_UPLOAD) {
                reportStatus = ReportStatus.FAILED_FILE_UPLOAD;
            }
			reportResultDTO = helper.updateFailedResultAndSendNotification(reportResultDTO, reportStatus, reportTemplateDTO, e);
			return reportResultDTO;
		}
	}
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/id/generate_report/GenerateReportService.java`

````java
package com.ocbc.ms.report.service.id.generate_report;

import com.ocbc.ms.report.core.adapter.elixir.ReportServiceFileUpload;
import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.JobMessageDTO;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.report.model.enums.ReportTriggerType;
import com.ocbc.ms.report.registry.ReportGeneratorRegistry;
import com.ocbc.ms.report.service.IReportGenerator;
import com.ocbc.ms.report.service.ITransactionReportService;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.Objects;

@Slf4j
@Component
@AllArgsConstructor
public class GenerateReportService {

    private final Map<String, ITransactionReportService> transactionReportServiceMap;
    private final ReportGeneratorRegistry registry;
    private final ReportServiceHelper helper;
    private final ReportServiceFileUpload fileUpload;

    private static final String END_WITH_PDF = "_PDF";
    private static final String END_WITH_CSV = "_CSV";

    public ReportResultDTO generateReport(JobMessageDTO jobMessageDTO) {
        log.debug("Start generate: reportCode - {}", jobMessageDTO.getReportRequestDTO().getTemplateKey());
        long startTime = ReportServiceHelper.getStartTime(jobMessageDTO.getReportRequestDTO()) ;
        long effectiveTimeout = helper.getEffectiveTimeout(jobMessageDTO);

        String beanName = jobMessageDTO.getReportTemplateDTO().getCode();
        beanName = jobMessageDTO.getReportTemplateDTO().getSettings().getFileUploadRequestDTO().getMimeType().toLowerCase().contains("pdf")
            ? beanName + END_WITH_PDF
            : beanName + END_WITH_CSV;

        ITransactionReportService service = transactionReportServiceMap.get(beanName);
        if (Objects.isNull(service)) {
            IReportGenerator generator = registry.getGenerator(beanName);
            if (Objects.isNull(generator)) {
                throw new IllegalArgumentException("No report transaction service found for type: " + jobMessageDTO.getReportRequestDTO().getTemplateKey());
            }
            ReportTriggerType triggerType = jobMessageDTO.getReportRequestDTO().getTriggerType();
            // execute engine
            log.debug("Generating, using startTime: {}, effectiveTimeout: {}, jobMessageDTO: {}", startTime,
                    effectiveTimeout, jobMessageDTO);
            ReportResultDTO reportResult = generator.generate(jobMessageDTO.getReportRequestDTO());
            double elapsedSeconds = ((double) System.nanoTime() - startTime) / 1000000000;
            log.info("result: {}", reportResult);

            if (ReportTriggerType.SYNC.equals(triggerType) ||
                    ReportTriggerType.ASYNC_WAIT.equals(triggerType) &&
                elapsedSeconds < effectiveTimeout) {
                helper.resultCompleted(reportResult);
                log.debug("Execute Completed, triggerType:{}", triggerType);
                return reportResult;
            }

            // Failed ASYNC execution, no need to upload
            if (!reportResult.getStatus().equals(ReportStatus.SUCCESS)) {
                return reportResult;
            }

            // Success ASYNC / timeout execution
            jobMessageDTO.setReportResultDTO(reportResult);
            fileUpload.upload(jobMessageDTO);
            log.debug("Execute Completed, triggerType:{}", triggerType);
            return reportResult;
        }

        // Execute ITransactionReportService
        ReportTriggerType triggerType = jobMessageDTO.getReportRequestDTO().getTriggerType();
        log.debug("Generating using ITransactionReportService, beanName: {}, triggerType: {}", beanName, triggerType);
        ReportResultDTO reportResult = service.generateReport(jobMessageDTO.getReportRequestDTO());
        
        boolean regularVa = RegularVaTemplate.find(jobMessageDTO.getReportRequestDTO().getTemplateKey()) != null;
        if (regularVa) {
            reportResult.setId(jobMessageDTO.getReportResultDTO().getId());
            if (triggerType == ReportTriggerType.SYNC) return reportResult;
            if (triggerType == ReportTriggerType.ASYNC_WAIT && helper.deliverRegularVa(reportResult)) return reportResult;
            jobMessageDTO.setReportResultDTO(reportResult);
            fileUpload.upload(jobMessageDTO);
            return reportResult;
        }
        if (ReportTriggerType.SYNC.equals(triggerType) || ReportTriggerType.ASYNC_WAIT.equals(triggerType)) {
            helper.resultCompleted(reportResult);
        } else if (reportResult.getStatus().equals(ReportStatus.SUCCESS)) {
            // For ASYNC, upload the result
            jobMessageDTO.setReportResultDTO(reportResult);
            fileUpload.upload(jobMessageDTO);
        }
        
        log.debug("Execute Completed using ITransactionReportService, triggerType:{}", triggerType);
        return reportResult;
    }
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportNameService.java`

````java
package com.ocbc.ms.report.service.query;

import java.util.*;
import java.util.stream.Collectors;

import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import org.modelmapper.ModelMapper;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import com.ocbc.ms.cust.entitlement.sdk.model.account.AccountEntitlementDTO;
import com.ocbc.ms.cust.entitlement.sdk.model.user.UserAdditionalEntitlementDTO;
import com.ocbc.ms.report.converter.entity.ReportNameConverter;
import com.ocbc.ms.report.converter.vo.ReportNameDTOConverter;
import com.ocbc.ms.report.core.config.Constant;
import com.ocbc.ms.report.model.dto.EntitlementValidationDTO;
import com.ocbc.ms.report.model.dto.ReportCombinedResponseDTO;
import com.ocbc.ms.report.model.dto.ReportNameDTO;
import com.ocbc.ms.report.model.dto.ReportNameTemplateDTO;
import com.ocbc.ms.report.model.dto.ReportTemplateDTO;
import com.ocbc.ms.report.model.dto.ReportTemplateSettingDTO;
import com.ocbc.ms.report.model.dto.ReportTransactionTypeDTO;
import com.ocbc.ms.report.model.dto.ReportTypeDTO;
import com.ocbc.ms.report.model.entity.ReportName;
import com.ocbc.ms.report.model.enums.EntitlementClientType;
import com.ocbc.ms.report.model.enums.EntitlementValue;
import com.ocbc.ms.report.model.enums.FileFormatIdFlag;
import com.ocbc.ms.report.repository.ReportNameRepository;
import com.ocbc.ms.report.service.ReportEntitlementService;
import com.ocbc.ms.utility.core.enums.StatusCode;

import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Service
@AllArgsConstructor
public class ReportNameService implements IReportNameService {

	private ReportNameRepository reportNameDAO;
    private ReportTemplateService reportTemplateService;
    private ReportNameConverter reportNameConverter;
    private ReportNameDTOConverter reportNameDTOConverter;
    private ReportEntitlementService reportEntitlementService;
    private ModelMapper baseModelMapper;
	private ReportServiceHelper helper;
	@Value("${com.ocbc.ms.customer.entitlement.notProdCodeSet:}")
	private List<String> notProdCodes;

	public static final String ENTITLEMENT_TYPE_FILE_FORMAT = "FILE_FORMAT";

    @Override
    public List<ReportNameDTO> getAllReportNameById(UUID id) {
        return reportNameDAO.findBytrxTypeIdAndStatusCode(id, StatusCode.ACTIVE)
				.stream()
				.map(reportNameConverter::convert)
				.collect(Collectors.toList());
    }

    @Override
    public List<ReportNameDTO> getAllReportName(List<ReportTransactionTypeDTO> trxType) {
        List<ReportNameDTO> reportName = new ArrayList<>();

        for (ReportTransactionTypeDTO rep : trxType) {
			reportName.addAll(reportNameDAO.findBytrxTypeIdAndStatusCode(rep.getId(), StatusCode.ACTIVE)
					.stream()
					.map(reportNameConverter::convert)
					.collect(Collectors.toList()));
        }
        return reportName;
    }

    @Override
	public List<ReportNameTemplateDTO> getAllReportNameMapTemplate(List<ReportTransactionTypeDTO> trxType,
			boolean validateEntitlement, EntitlementClientType entitlementClientType,  String orgId) {

    	List<ReportNameTemplateDTO> reportNameTemplate = new ArrayList<>();
		for (ReportTransactionTypeDTO rep : trxType) {
			List<ReportName> entities = reportNameDAO.findBytrxTypeIdAndStatusCode(rep.getId(), StatusCode.ACTIVE);
			for (ReportName repN : entities) {
				ReportTemplateDTO repTDTO = reportTemplateService
						.getReportTemplateIdOrCode(repN.getReportTemplateId().toString());

					reportNameTemplate.add(reportNameDTOConverter.toReportNameTemplateDTO(repN.getSearchLayout(), repTDTO));
			}
		}

		// No Entitlement check
		if (!validateEntitlement)
			return reportNameTemplate;

		// Entitlement check
		return filterEntitlement(reportNameTemplate, entitlementClientType, orgId);
    }

    @Override
	public List<ReportNameTemplateDTO> getAllReportNameMapTemplateById(UUID id,
			boolean validateEntitlement, EntitlementClientType entitlementClientType, String orgId) {

        List<ReportNameTemplateDTO> reportNameTemplate = new ArrayList<>();

		List<ReportName> entities = reportNameDAO.findBytrxTypeIdAndStatusCode(id, StatusCode.ACTIVE);
		for (ReportName repN : entities) {
			ReportTemplateDTO repTDTO = reportTemplateService
					.getReportTemplateIdOrCode(repN.getReportTemplateId().toString());

				reportNameTemplate.add(reportNameDTOConverter.toReportNameTemplateDTO(repN.getSearchLayout(), repTDTO));

		}

		// No Entitlement check
		if (!validateEntitlement)
			return reportNameTemplate;

        // Entitlement check
     	return filterEntitlement(reportNameTemplate, entitlementClientType, orgId);
    }

    private List<ReportNameTemplateDTO> filterEntitlement(List<ReportNameTemplateDTO> reportNameTemplate, EntitlementClientType entitlementClientType, String orgId) {
    	// validate empty
		if (reportNameTemplate.isEmpty())
			return Collections.emptyList();

		// Super User is always entitled
		if (helper.isSuperUser()) {
			log.debug("True. SuperUser Entitled");
			return reportNameTemplate;
		}

		// validate entitlement
		Set<String> entitlementCodes = reportNameTemplate.stream()
				.filter(o -> o.getSettings().getEntitlementCode() != null)
				.map(o -> o.getSettings().getEntitlementCode())
				.collect(Collectors.toSet());
		Set<UUID> fileFormatIds = reportNameTemplate.stream()
				.filter(o -> o.getSettings().getFileFormatId() != null)
				.map(o -> o.getSettings().getFileFormatId())
				.collect(Collectors.toSet());

		// filter orgId if sent from input, else no filtering
		Set<String> functions = new HashSet<>(entitlementCodes);
		if(orgId != null) {
			List<String> orgFunctionCode = reportEntitlementService.getOrgFunctionCode(entitlementClientType, entitlementCodes, orgId);
			functions.retainAll(orgFunctionCode);
		}

		// account entitlement
		AccountEntitlementDTO accountEntitlementDTO = AccountEntitlementDTO.builder().entitlementItems(new ArrayList<>()).build();
		if (!functions.isEmpty())
			accountEntitlementDTO = reportEntitlementService.getWorkflowUserEntitlement(entitlementClientType, new ArrayList<>(functions));

		AccountEntitlementDTO finalAccountEntitlementDTO = accountEntitlementDTO;
		UserAdditionalEntitlementDTO userAdditionalEntitlementDTO = reportEntitlementService.getEntitlementFileFormat(entitlementClientType, new ArrayList<>(fileFormatIds));
		reportNameTemplate.removeIf(t -> {
			ReportTemplateSettingDTO settings = t.getSettings();
			String fileFormatIdFlag = settings.getFileFormatIdFlag();
			EntitlementValidationDTO entitlementValidationDTO = reportEntitlementService.validateEntitlement(
					finalAccountEntitlementDTO, settings.getEntitlementCode(),
					null, null, null, // list NOT checking account
					userAdditionalEntitlementDTO, settings.getFileFormatId());
			log.debug("Validate id:{}, cd:{}, fileFormatIdFlag: {}, result:{}", t.getId(), t.getCd(), fileFormatIdFlag,
					entitlementValidationDTO);
			
			// File type validation still show in list, but blocked during generate
			EntitlementValue entitlementValue = entitlementValidationDTO.getEntitlementValue();
			return !EntitlementValue.VALID.equals(entitlementValue) && (
					FileFormatIdFlag.Constants.FILTERED_LIST.equals(fileFormatIdFlag) || // ms-portfolio filter out from list
					!EntitlementValue.NO_FILE_TYPE_ENTITLEMENT.equals(entitlementValue)); // DCI-17786, MFE show in list but block upon generate
		});

		return reportNameTemplate;
    }

    @Override
    public void createReportName(ReportNameDTO reportName) {
    	reportName.setStatusCode(StatusCode.ACTIVE);
    	reportNameDAO.saveAndFlush(reportNameDTOConverter.convert(reportName));
    }

    @Override
    public void deleteReportName(ReportNameDTO reportName) {
    	reportNameDAO.delete(reportNameDTOConverter.convert(reportName));
    }
    
	@Override
	public List<ReportCombinedResponseDTO> getReportNameCombined(boolean validateEntitlement,
			EntitlementClientType entitlementClientType, String orgId) {
		
		List<Object[]> combinedDTOs = reportNameDAO.getJoinTableDataFields(Constant.BOOLEAN_YES, StatusCode.ACTIVE);
		List<ReportCombinedResponseDTO> reportCombinedResponseDTOs = new ArrayList<>();
		for (Object[] objects : combinedDTOs) {
			// validate
			if (objects == null)
				continue;

			// init
			ReportCombinedResponseDTO reportCombinedResponseDTO = new ReportCombinedResponseDTO();
			
			// template
			if (objects[0] != null && objects[1] != null) {
				ReportNameDTO reportNameDTO = baseModelMapper.map(objects[0], ReportNameDTO.class);
				ReportTemplateDTO reportTemplateDTO = baseModelMapper.map(objects[1], ReportTemplateDTO.class);
				reportCombinedResponseDTO.setReportNameTemplateDTO(reportNameDTOConverter
						.toReportNameTemplateDTO(reportNameDTO.getSearchLayout(), reportTemplateDTO));
			}
			if (objects[2] != null) { // transaction type
				reportCombinedResponseDTO
						.setReportTransactionTypeDTO(baseModelMapper.map(objects[2], ReportTransactionTypeDTO.class));
			}
			if (objects[3] != null) { // type
				reportCombinedResponseDTO.setReportTypeDTO(baseModelMapper.map(objects[3], ReportTypeDTO.class));
			}
			
			// Add to main return list
			reportCombinedResponseDTOs.add(reportCombinedResponseDTO);
		}
		return filterEntitlementCombined(reportCombinedResponseDTOs, entitlementClientType, orgId);
	}

	private List<ReportCombinedResponseDTO> filterEntitlementCombined(List<ReportCombinedResponseDTO> reportCombinedResponseDTOs, EntitlementClientType entitlementClientType, String orgId) {
		// validate empty
		if (reportCombinedResponseDTOs.isEmpty())
			return Collections.emptyList();

		// Super User is always entitled
		if (helper.isSuperUser()) {
			log.debug("True. SuperUser Entitled");
			return reportCombinedResponseDTOs;
		}

		// init
		Set<String> functionCodes = reportCombinedResponseDTOs.stream()
				.filter(o -> o.getReportNameTemplateDTO().getSettings().getEntitlementCode() != null)
				.map(o -> o.getReportNameTemplateDTO().getSettings().getEntitlementCode())
				.collect(Collectors.toSet());
		Set<UUID> fileFormatIds = reportCombinedResponseDTOs.stream()
				.filter(o -> o.getReportNameTemplateDTO().getSettings().getFileFormatId() != null)
				.map(o -> o.getReportNameTemplateDTO().getSettings().getFileFormatId())
				.collect(Collectors.toSet());

		// filter orgId if sent from input, else no filtering
		Set<String> functions = new HashSet<>(functionCodes);
		if(orgId != null) {
			List<String> orgFunctionCode = reportEntitlementService.getOrgFunctionCode(entitlementClientType, functionCodes, orgId);
			functions.retainAll(orgFunctionCode);
		}

		// account entitlement
		AccountEntitlementDTO accountEntitlementDTO = AccountEntitlementDTO.builder().entitlementItems(new ArrayList<>()).build();
		if (!functions.isEmpty())
			accountEntitlementDTO = reportEntitlementService.getWorkflowUserEntitlement(entitlementClientType, new ArrayList<>(functions));

		//to get user entitlement
		List<String> entitledFunctions = reportEntitlementService.getEntitledFunctions();
		if (entitledFunctions != null) {
			Set<String> allFunctions = new HashSet<>(entitledFunctions);
			reportCombinedResponseDTOs.removeIf(reportCombinedResponseDTO -> {
				ReportTransactionTypeDTO reportTransactionTypeDTO = reportCombinedResponseDTO.getReportTransactionTypeDTO();
				if (null != reportTransactionTypeDTO) {
					String code = reportTransactionTypeDTO.getCode();
					// VirtualAccount is a category. The customer template entitlement is validated below.
                    String report = reportCombinedResponseDTO.getReportNameTemplateDTO().getCd();
                    if ("VirtualAccount".equals(code) && ("ADMRPTC010".equals(report) || "ADMRPTC011".equals(report))) {
                        return false;
                    }
                    return !notProdCodes.contains(code) && !allFunctions.contains(code);
				}
				return false;
			});
		}

		UserAdditionalEntitlementDTO userAdditionalEntitlementDTO = reportEntitlementService.getEntitlementFileFormat(entitlementClientType, new ArrayList<>(fileFormatIds));
		AccountEntitlementDTO finalAccountEntitlementDTO = accountEntitlementDTO;
		reportCombinedResponseDTOs.removeIf(t -> {
			// init
			ReportNameTemplateDTO reportNameTemplateDTO = t.getReportNameTemplateDTO();
			ReportTemplateSettingDTO settings = reportNameTemplateDTO.getSettings();
			String fileFormatIdFlag = settings.getFileFormatIdFlag();
			EntitlementValidationDTO entitlementValidationDTO = reportEntitlementService.validateEntitlement(
					finalAccountEntitlementDTO, settings.getEntitlementCode(),
					null, null, null, // list NOT checking account
					userAdditionalEntitlementDTO, settings.getFileFormatId());
			log.debug("Validate id:{}, cd:{}, fileFormatIdFlag:{}, result:{}", reportNameTemplateDTO.getId(),
					reportNameTemplateDTO.getCd(), fileFormatIdFlag, entitlementValidationDTO);

			// File type validation still show in list, but blocked during generate
			EntitlementValue entitlementValue = entitlementValidationDTO.getEntitlementValue();
			return !EntitlementValue.VALID.equals(entitlementValue) && (
						FileFormatIdFlag.Constants.FILTERED_LIST.equals(fileFormatIdFlag) || // ms-portfolio filter out from list
						!EntitlementValue.NO_FILE_TYPE_ENTITLEMENT.equals(entitlementValue)); // DCI-17786, MFE show in list but block upon generate
		});

		return reportCombinedResponseDTOs;
	}
}
````

### `ms-report/ms-report-core/src/main/java/com/ocbc/ms/report/service/query/ReportResultQueryService.java`

````java
package com.ocbc.ms.report.service.query;

import java.util.UUID;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;

import com.ocbc.ms.report.model.enums.ReportErrorCode;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.utility.core.enums.StatusCode;
import com.ocbc.ms.utility.core.util.annotation.HaveContext;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.ocbc.ms.report.converter.entity.ReportResultConverter;
import com.ocbc.ms.report.model.entity.ReportResult;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.repository.ReportProcessRepository;

import lombok.AllArgsConstructor;

@Service
@Transactional
@AllArgsConstructor
@HaveContext
public class ReportResultQueryService {
	private ReportResultConverter entityConverter;
	private ReportProcessRepository repository;
    private final RequestSynchronizationManager caller;
	
	public ReportResultDTO getByRequestId(UUID requestId) {
		ReportResult reportResult = 
			repository.findByRequestIdAndStatusCode(requestId, StatusCode.ACTIVE).orElseThrow(() ->
					new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND,"Report Result not found, requestId=" + requestId)
	);
		RegularVaTemplate.checkOwner(reportResult.getReportJobRequest(), caller);
        return entityConverter.convert(reportResult);
	}
	
	public ReportResultDTO getByResultId(UUID id) {
		ReportResult reportResult = 
			repository.findByIdAndStatusCode(id, StatusCode.ACTIVE).orElseThrow(() ->
					new GenericBadException(ReportErrorCode.ENTITY_NOT_FOUND,"Report Result not found, requestId=" + id));
		RegularVaTemplate.checkOwner(reportResult.getReportJobRequest(), caller);
        return entityConverter.convert(reportResult);
	}
}
````

### `ms-report/ms-report-core/src/test/java/com/ocbc/ms/report/core/adapter/elixir/RegularVaFileUploadTest.java`

````java
package com.ocbc.ms.report.core.adapter.elixir;

import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.filerepository.model.dto.FileDTO;
import com.ocbc.ms.filerepository.model.dto.request.UploadRequestDTO;
import com.ocbc.ms.report.core.config.ReportConfiguration;
import com.ocbc.ms.report.core.property.ReportProperty;
import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.*;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import org.junit.jupiter.api.Test;
import org.springframework.http.*;
import org.springframework.util.MultiValueMap;
import org.springframework.web.client.RestTemplate;

import java.util.HashMap;
import java.util.UUID;

import static java.nio.charset.StandardCharsets.UTF_8;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class RegularVaFileUploadTest {
    private static final String URL = "http://repository/v2/files";
    private final RestTemplate http = mock(RestTemplate.class);
    private final ReportConfiguration config = new ReportConfiguration();
    private final UUID fileId = UUID.randomUUID();

    private ReportServiceFileUpload uploader() {
        var properties = new ReportProperty();
        properties.getFileUpload().setRemoteUploadUrl(URL);
        return new ReportServiceFileUpload(properties, config.reportObjectMapper(), config.reportModelMapper(),
                http, new ReportServiceHelper());
    }

    private JobMessageDTO job(RegularVaTemplate template) {
        var file = new FileDTO();
        file.setDetail(new HashMap<>());
        file.getDetail().put("reportName", template.member() ? "Regular Virtual Account Member Summary"
                : "Regular Virtual Account Transaction History");
        var upload = new UploadRequestDTO();
        upload.setFile(file);
        upload.setStorePolicyName("DEFAULT_ID_S3");
        upload.setMimeType(template.pdf ? "application/pdf" : "text/csv");
        var settings = ReportTemplateSettingDTO.builder().fileUploadRequestDTO(upload).build();
        return JobMessageDTO.builder()
                .reportTemplateDTO(ReportTemplateDTO.builder().settings(settings).build())
                .reportRequestDTO(ReportRequestDTO.builder().templateKey(template.id).build())
                .reportResultDTO(ReportResultDTO.builder().fileName(template.pdf ? "report.pdf" : "report.csv")
                        .result(new byte[]{1, 2}).status(ReportStatus.SUCCESS).build())
                .build();
    }

    private ResponseEntity<byte[]> receipt(String status) {
        return ResponseEntity.status(HttpStatus.CREATED).body(("{\"file\":{\"id\":\"" + fileId
                + "\",\"status\":\"" + status + "\"}}").getBytes(UTF_8));
    }

    @Test
    void uploadUsesRepositoryCodesAndMultipartContract() {
        when(http.postForEntity(eq(URL), any(HttpEntity.class), eq(byte[].class))).thenAnswer(call -> {
            HttpEntity<?> entity = call.getArgument(1);
            assertEquals(MediaType.MULTIPART_FORM_DATA, entity.getHeaders().getContentType());
            var parts = (MultiValueMap<?, ?>) entity.getBody();
            assertTrue(parts.containsKey("inputFile"));
            assertTrue(parts.containsKey("uploadRequest"));
            return receipt("UPLOAD_SUCCESS");
        });
        for (var template : RegularVaTemplate.values()) {
            var job = job(template);
            var uploaded = uploader().upload(job);
            var detail = uploaded.getFile().getDetail();
            assertEquals("report", uploaded.getKind());
            assertEquals("DEFAULT_ID_S3", uploaded.getStorePolicyName());
            assertEquals("RPT_TYP_TRX", detail.get("transactionType"));
            assertEquals(template.member() ? "ADMRPT011" : "ADMRPT010", detail.get("fileType"));
            assertEquals(detail.get("fileType"), detail.get("reportId"));
            assertEquals(detail.get("fileType"), detail.get("reportCode"));
            assertEquals(template.pdf ? "pdf" : "csv", detail.get("fileFormat"));
            assertEquals(fileId.toString(), job.getReportResultDTO().getResultDetails().get(RegularVaTemplate.FILE_ID));
        }
    }

    @Test
    void createdResponseWithFailedStorageNeverPublishesAnId() {
        var job = job(RegularVaTemplate.MEMBER_CSV);
        when(http.postForEntity(eq(URL), any(HttpEntity.class), eq(byte[].class))).thenReturn(receipt("UPLOAD_FAILED"));
        assertThrows(GenericBadException.class, () -> uploader().upload(job));
        assertEquals(ReportStatus.FAILED_FILE_UPLOAD, job.getReportResultDTO().getStatus());
        assertFalse(job.getReportResultDTO().getResultDetails().containsKey(RegularVaTemplate.FILE_ID));
    }
}
````

### `ms-report/ms-report-model/src/main/java/com/ocbc/ms/report/model/dto/ReportRequestDTO.java`

````java
package com.ocbc.ms.report.model.dto;

import java.io.Serial;
import java.io.Serializable;
import java.util.*;

import jakarta.validation.constraints.NotEmpty;

import com.ocbc.ms.filerepository.model.dto.request.UploadRequestDTO;
import com.ocbc.ms.report.model.enums.ReportTriggerChannel;
import com.ocbc.ms.report.model.enums.ReportTriggerType;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder(toBuilder = true)
public class ReportRequestDTO implements Serializable {
	@Serial
	private static final long serialVersionUID = -1786600056913297495L;
	
	private UUID parentRequestId; // auto field, original request id before partitioned
	
	@Builder.Default
	private UUID id = UUID.randomUUID(); // id of current request, may change after partitioned

    private String channel;
	
	private Long resultTimeout;

    private String lang;
	
	@NotEmpty
	private String templateKey;
	
	@Builder.Default
	private Map<String, String> parameters = new HashMap<>();
	
	@Builder.Default
	@lombok.ToString.Exclude
	private Map<String, String> headers = new HashMap<>(); // forward to FileRepo
	
	private UploadRequestDTO fileUploadRequestDTO; // forward to FileRepo
	
	private ReportTriggerType triggerType;
	
	private ReportTriggerChannel triggerChannel;

	//ID Changes
	private Object data;
}
````

### `ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/RegularVaExportController.java`

````java
package com.ocbc.ms.report.websvc.controller;

import com.ocbc.ms.report.service.id.RegularVaHistoryReport;
import com.ocbc.ms.report.service.id.RegularVaClient;
import lombok.RequiredArgsConstructor;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestHeader;
import java.util.Map;
import org.springframework.http.CacheControl;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequiredArgsConstructor
@RequestMapping("/v1")
public class RegularVaExportController {
    private final RegularVaHistoryReport renderer;
    private final RegularVaClient client;

    @GetMapping("/regular-va/company-code/list")
    public ResponseEntity<List<RegularVaClient.Company>> companies(@RequestHeader Map<String, String> headers) {
        return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(client.companies(headers));
    }

    @PostMapping(value = "/internal/regular-va-export/pdf", consumes = MediaType.APPLICATION_JSON_VALUE,
            produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
    public ResponseEntity<byte[]> pdf(@RequestBody List<RegularVaHistoryReport.Row> rows) {
        return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(renderer.pdf(rows));
    }

    @PostMapping(value = "/internal/regular-va-export/csv", consumes = MediaType.APPLICATION_JSON_VALUE,
            produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
    public ResponseEntity<byte[]> csv(@RequestBody List<RegularVaHistoryReport.Row> rows) {
        return ResponseEntity.ok().cacheControl(CacheControl.noStore()).body(renderer.csv(rows));
    }
}
````

### `ms-report/ms-report-svc/src/main/java/com/ocbc/ms/report/websvc/controller/ReportController.java`

````java
package com.ocbc.ms.report.websvc.controller;

import java.util.Map;
import java.util.UUID;

import jakarta.validation.Valid;

import jakarta.validation.constraints.NotNull;
import org.springframework.http.*;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.CrossOrigin;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.model.enums.EntitlementClientType;
import com.ocbc.ms.report.model.enums.ReportTriggerChannel;
import com.ocbc.ms.report.model.enums.RequestParameter;
import com.ocbc.ms.report.service.IReportService;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import com.ocbc.ms.report.service.id.RegularVaClient;
import com.ocbc.ms.report.service.query.ReportResultQueryService;

import lombok.AllArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Validated
@RestController
@AllArgsConstructor
@RequestMapping("/v1")
@CrossOrigin
public class ReportController {
	private IReportService reportService;
	private ReportResultQueryService reportQuery;
    private RegularVaClient vaClient;

    private static void bindCustomerRequest(ReportRequestDTO request, Map<String, String> headers) {
        request.setTemplateKey(RegularVaTemplate.customerKey(request.getTemplateKey(), headers));
        request.setHeaders(headers);
        request.setTriggerChannel(ReportTriggerChannel.CFO);
    }
    
    @PostMapping(value="/register-async-wait", consumes = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<byte[]> registerAsyncWait(
    		@Valid @RequestBody ReportRequestDTO request, 
    		@RequestParam(required = false) String partitionerName,
    		@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers ) {
		log.debug("registerAsyncWait, template: {}", request.getTemplateKey());
		    	
    	// trigger
        bindCustomerRequest(request, headers);
		ReportResultDTO result = reportService.registerAsyncWait(request, partitionerName, entitlementClientType);

    	// return
    	HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
    	return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
    }
    
    @PostMapping(value="/register-sync", consumes = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<byte[]> registerSync(
    		@Valid @RequestBody ReportRequestDTO request,
    		@RequestParam(required = false) String partitionerName,
    		@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers ) {
    	log.debug("registerSync, template: {}", request.getTemplateKey());
    	
    	// trigger
        bindCustomerRequest(request, headers);
    	ReportResultDTO result = reportService.registerSync(request, partitionerName, entitlementClientType);
    	
    	// return
    	HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
    	return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
    }
    
    @PostMapping(value="/register-async", consumes = MediaType.APPLICATION_JSON_VALUE)
    public ReportResultDTO registerAsync(
			@Valid @RequestBody ReportRequestDTO request,
			@RequestParam(required = false) String partitionerName,
			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers) {
    	log.debug("registerAsync, template: {}", request.getTemplateKey());
    	
		//for forward headers
        bindCustomerRequest(request, headers);
    	return reportService.registerAsync(request, partitionerName, entitlementClientType);
    }
    
    @GetMapping("/report-result/{requestId}")
    public ReportResultDTO getReportResult(@NotNull @PathVariable UUID requestId) {
    	log.debug("getReportResult, requestId:{}", requestId);
    	
    	ReportResultDTO result = reportQuery.getByRequestId(requestId);
    	result.setResult(null);
    	return result;
    }
    
    @GetMapping("/report-result/{requestId}/result")
    public ResponseEntity<byte[]> getReportResultContent(@NotNull @PathVariable UUID requestId,
            @RequestHeader Map<String, String> headers) {
    	log.debug("getReportResultContent, requestId:{}", requestId);
    	
    	// trigger
    	ReportResultDTO result = reportQuery.getByRequestId(requestId);
        var job = result.getReportJobRequest();
        var template = job == null ? null : RegularVaTemplate.find(job.getTemplateKey());
        if (template != null) {
            if (result.getStatus() != ReportStatus.SUCCESS) {
                return ResponseEntity.status(ReportStatus.isFailed(result.getStatus()) ? HttpStatus.CONFLICT : HttpStatus.ACCEPTED)
                        .header("report-status", result.getStatus().getValue()).build();
            }
            String fileId = result.getResultDetails().get(RegularVaTemplate.FILE_ID);
            if (fileId != null) {
                // Recheck repository access even when report result storage is enabled.
                result.setResult(vaClient.download(fileId, template.pdf, headers));
            } else if (result.getResult() == null) {
                return ResponseEntity.notFound().build();
            }
        }

    	// return
    	HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
    	return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
    }

    @PostMapping(value="/report-processing", consumes = MediaType.APPLICATION_JSON_VALUE)
    public ResponseEntity<byte[]> reportProcessing(
            @Valid @RequestBody ReportRequestDTO request,
            @RequestHeader Map<String, String> headers ) {
        log.debug("reportProcessing, template: {}", request.getTemplateKey());

        // trigger
        bindCustomerRequest(request, headers);
        ReportResultDTO result = reportService.generateReport(request);

        // return
        HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
        return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
    }

	@PostMapping(value="/generate-report-sync", consumes = MediaType.APPLICATION_JSON_VALUE)
	public ResponseEntity<byte[]> generateReportSync(
			@Valid @RequestBody ReportRequestDTO request,
			@RequestParam(required = false) String partitionerName,
			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers ) {
		log.debug("registerSync, template: {}", request.getTemplateKey());

		// trigger
        bindCustomerRequest(request, headers);
		ReportResultDTO result = reportService.generateReportSync(request, partitionerName, entitlementClientType);

		// return
		HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
		return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
	}

	@PostMapping(value="/generate-report-async-wait", consumes = MediaType.APPLICATION_JSON_VALUE)
	public ResponseEntity<byte[]> generateReportAsyncWait(
			@Valid @RequestBody ReportRequestDTO request,
			@RequestParam(required = false) String partitionerName,
			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers ) {
		log.debug("generateReportAsyncWait, template: {}", request.getTemplateKey());

		// trigger
        bindCustomerRequest(request, headers);
		ReportResultDTO result = reportService.generateReportAsyncWait(request, partitionerName, entitlementClientType);

		// return
		HttpHeaders header = ReportServiceHelper.buildHeaderValue(result);
		return new ResponseEntity<>(result.getResult(), header, HttpStatus.OK);
	}

	@PostMapping(value="/generate-report-async", consumes = MediaType.APPLICATION_JSON_VALUE)
	public ReportResultDTO generateReportAsync(
			@Valid @RequestBody ReportRequestDTO request,
			@RequestParam(required = false) String partitionerName,
			@RequestParam(value = RequestParameter.Constants.ENTITLEMENT_CLIENT_TYPE, required = false) EntitlementClientType entitlementClientType,
			@RequestHeader Map<String, String> headers) {
		log.debug("registerAsync, template: {}", request.getTemplateKey());

		//for forward headers
        bindCustomerRequest(request, headers);
		return reportService.generateReportAsync(request, partitionerName, entitlementClientType);
	}
}
````

### `ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/service/id/RegularVaReportTest.java`

````java
package com.ocbc.ms.report.service.id;

import com.itextpdf.kernel.pdf.PdfDocument;
import com.itextpdf.kernel.pdf.PdfReader;
import com.itextpdf.kernel.pdf.canvas.parser.PdfTextExtractor;
import com.ocbc.ms.core.exception.GenericBadException;
import com.ocbc.ms.report.core.utils.ReportServiceHelper;
import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.utility.core.service.RequestSynchronizationManager;
import org.junit.jupiter.api.Test;
import org.springframework.http.MediaType;

import java.io.ByteArrayInputStream;
import java.io.IOException;
import java.math.BigDecimal;
import java.util.*;

import static java.nio.charset.StandardCharsets.UTF_8;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class RegularVaReportTest {
    private final RegularVaClient client = mock(RegularVaClient.class);
    private final RequestSynchronizationManager caller = mock(RequestSynchronizationManager.class);
    private final RegularVaHistoryReport renderer = new RegularVaHistoryReport(caller, client);
    private final RegularVaClient.Member member = new RegularVaClient.Member("8888 - Example", "001234567890",
            "Member", "July", new BigDecimal("12345.00"), "2024-07-02 19:14:52", "NON AUTO DEBIT");

    private ReportRequestDTO request(RegularVaTemplate template) {
        return ReportRequestDTO.builder().templateKey(template.id)
                .parameters(Map.of("P_VA_CODE", "8888", "printedBy", "MAKER")).build();
    }

    @Test
    void formatAliasesAreScopedToIndonesia() {
        String alias = "ADMRPTC010_PDF";
        assertEquals(RegularVaTemplate.HISTORY_PDF.id, RegularVaTemplate.customerKey(alias, Map.of("X-Source-Country", "ID")));
        assertEquals(alias, RegularVaTemplate.customerKey(alias, Map.of("X-Source-Country", "SG")));
        assertNull(RegularVaTemplate.find(alias));
    }

    @Test
    void csvHeadersAmountsAndLeadingZerosMatchTemplate() {
        var input = request(RegularVaTemplate.MEMBER_CSV);
        when(client.members(input)).thenReturn(List.of(member));
        var result = renderer.render(input, RegularVaTemplate.MEMBER_CSV);
        assertEquals("\"\"\r\n\"Company Code\",\"#\",\"Member Code\",\"Member Name\",\"Period\",\"Amount\","
                + "\"Last Upload Date\",\"Last Upload Time\",\"Customer Type\"\r\n"
                + "\"8888 - Example\",\"1\",\"'001234567890\",\"Member\",\"July\",\"12,345.00\","
                + "\"02 Jul 2024\",\"19:14:52\",\"NON AUTO DEBIT\"\r\n", new String(result.getResult(), UTF_8));
        var headers = ReportServiceHelper.buildHeaderValue(result);
        assertEquals(result.getFileName(), headers.getContentDisposition().getFilename());
        assertEquals("csv", headers.getContentType().getSubtype());
    }

    @Test
    void historyCsvEscapesTextAndSkipsClientSuppliedRows() {
        var input = request(RegularVaTemplate.HISTORY_CSV);
        var row = new RegularVaHistoryReport.Row("2026-09-14", "ATM TRANSACTION", "14 - Transfer Masuk",
                "VA8888001234567890", "=1+1", "A, B", null, null, BigDecimal.TEN);
        when(client.history(input)).thenReturn(List.of(row));
        var result = renderer.render(input, RegularVaTemplate.HISTORY_CSV);
        String csv = new String(result.getResult(), UTF_8);
        assertTrue(csv.startsWith("\"\"\r\n\"Transaction Date\",\"Channel\",\"Transaction Type\""));
        assertTrue(csv.endsWith("\"14 Sep 2026\",\"ATM TRANSACTION\",\"14 - Transfer Masuk\","
                + "\"VA8888001234567890\",\"'=1+1\",\"A, B\",\"\",\"\",\"10.00\"\r\n"));
        input.setData(List.of(row));
        assertThrows(IllegalArgumentException.class, () -> renderer.render(input, RegularVaTemplate.HISTORY_CSV));
        verify(client, times(1)).history(input);
    }

    @Test
    void paginatedAndEmptyPdfsKeepHeadersAndFooter() throws IOException {
        for (var template : List.of(RegularVaTemplate.MEMBER_PDF, RegularVaTemplate.HISTORY_PDF)) {
            var input = request(template);
            if (template.member()) when(client.members(input)).thenReturn(Collections.nCopies(21, member));
            else when(client.history(input)).thenReturn(List.of());
            var result = renderer.render(input, template);
            assertEquals(MediaType.APPLICATION_PDF, ReportServiceHelper.buildHeaderValue(result).getContentType());
            try (var pdf = new PdfDocument(new PdfReader(new ByteArrayInputStream(result.getResult())))) {
                assertEquals(template.member() ? 3 : 1, pdf.getNumberOfPages());
                for (int page = 1; page <= pdf.getNumberOfPages(); page++) {
                    var text = PdfTextExtractor.getTextFromPage(pdf.getPage(page));
                    assertTrue(text.contains("SUMMARY REPORT"));
                    assertTrue(text.contains("MAKER"));
                    assertTrue(text.contains(template.member() ? "Member Code" : "Channel"));
                }
            }
        }
    }

    @Test
    void rejectsRetrievalByAnotherOrganization() {
        var input = request(RegularVaTemplate.MEMBER_CSV);
        input.setParameters(Map.of("vaOrg", "ORG", "vaOwner", "user"));
        when(caller.getCurrentOrgId()).thenReturn("OTHER");
        assertThrows(GenericBadException.class, () -> RegularVaTemplate.checkOwner(input, caller));
    }
}
````

### `ms-report/ms-report-svc/src/test/java/com/ocbc/ms/report/websvc/controller/ReportControllerTest.java`

````java
package com.ocbc.ms.report.websvc.controller;

import static org.mockito.Mockito.verify;

import java.io.IOException;
import java.time.OffsetDateTime;
import java.util.HashMap;
import java.util.UUID;
import com.ocbc.ms.report.service.id.RegularVaClient;
import com.ocbc.ms.report.service.id.RegularVaTemplate;
import static org.junit.jupiter.api.Assertions.assertArrayEquals;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.Mockito;
import org.mockito.MockitoAnnotations;
import org.mockito.junit.jupiter.MockitoExtension;

import com.ocbc.ms.report.model.dto.ReportRequestDTO;
import com.ocbc.ms.report.model.dto.ReportResultDTO;
import com.ocbc.ms.report.model.enums.ReportStatus;
import com.ocbc.ms.report.service.ReportService;
import com.ocbc.ms.report.service.query.ReportResultQueryService;

@ExtendWith(MockitoExtension.class)
class ReportControllerTest {
	@InjectMocks
	private ReportController controller;
	
	@Mock private ReportService reportService;
	@Mock private ReportResultQueryService reportQuery;
    @Mock private RegularVaClient vaClient;
	
	private ReportResultDTO reportResultVO;

	@BeforeEach
	void setUp() throws Exception {
		MockitoAnnotations.initMocks(this);
		
		reportResultVO = ReportResultDTO.builder()
				.id(UUID.randomUUID())
				.requestId(UUID.randomUUID())
				.status(ReportStatus.SUCCESS)
				.resultDetails(new HashMap<>())
				.build();
		reportResultVO.setCreatedTime(OffsetDateTime.now());
		reportResultVO.setLastUpdatedTime(OffsetDateTime.now());
	}

	@Test
	void givenValidExecution_WhenRegisterAsync_ThenExecuted() {
		// mock
		Mockito.when(reportService.registerAsync(Mockito.any(), Mockito.any(), Mockito.any()))
			.thenReturn(reportResultVO);

		// test
		controller.registerAsync(ReportRequestDTO.builder()
				.build(), "mock-partitioner", null, new HashMap<>());
		verify(reportService, Mockito.times(1)).registerAsync(Mockito.any(), Mockito.any(), Mockito.any());
	}

	@Test
	void givenValidExecution_WhenRegisterSync_ThenExecuted() throws IOException {
		// mock
		Mockito.when(reportService.registerSync(Mockito.any(), Mockito.any(), Mockito.any()))
			.thenReturn(reportResultVO);

		// test
		controller.registerSync(ReportRequestDTO.builder()
				.build(), "mock-partitioner", null, new HashMap<>());
		verify(reportService, Mockito.times(1)).registerSync(Mockito.any(), Mockito.any(), Mockito.any());
	}

	@Test
	void givenValidExecution_WhenRegisterAsyncWait_ThenExecuted() {
		// mock
		Mockito.when(reportService.registerAsyncWait(Mockito.any(), Mockito.any(), Mockito.any()))
			.thenReturn(reportResultVO);

		// test
		controller.registerAsyncWait(ReportRequestDTO.builder()
				.build(), "mock-partitioner", null, new HashMap<>());
		verify(reportService, Mockito.times(1)).registerAsyncWait(Mockito.any(), Mockito.any(), Mockito.any());
	}

	@Test
	void givenValidRequestId_WhenGetReportResult_ThenReturnResult() {
		// mock
		UUID requestId = UUID.randomUUID();
		Mockito.when(reportQuery.getByRequestId(requestId))
			.thenReturn(reportResultVO);
		
		// test
		controller.getReportResult(requestId);
		verify(reportQuery, Mockito.times(1)).getByRequestId(requestId);
	}
	
    @Test
    void asyncMemberReportDownloadsUsingRepositoryReceipt() {
        String fileId = UUID.randomUUID().toString();
        var id = reportResultVO.getRequestId();
        var headers = new HashMap<String, String>();
        reportResultVO.setReportJobRequest(ReportRequestDTO.builder().templateKey(RegularVaTemplate.MEMBER_PDF.id).build());
        reportResultVO.setResult(new byte[]{0}); // An archived report still requires a repository access check.
        reportResultVO.getResultDetails().put(RegularVaTemplate.FILE_ID, fileId);
        Mockito.when(reportQuery.getByRequestId(id)).thenReturn(reportResultVO);
        byte[] file = new byte[]{37, 80, 68, 70};
        Mockito.when(vaClient.download(fileId, true, headers)).thenReturn(file);
        assertArrayEquals(file, controller.getReportResultContent(id, headers).getBody());
    }

	@Test
	void givenValidRequestId_WhenGetReportResultContent_ThenReturnContent() {
		// mock
		reportResultVO.setResultDetails(null);
		reportResultVO.setCreatedTime(null);
		reportResultVO.setLastUpdatedTime(null);
		UUID requestId = UUID.randomUUID();
		Mockito.when(reportQuery.getByRequestId(requestId))
			.thenReturn(reportResultVO);
		
		// test
		controller.getReportResultContent(requestId, new HashMap<>());
		verify(reportQuery, Mockito.times(1)).getByRequestId(requestId);
	}
}
````

### `ms-virtual-account-corp/config/db/migration/id/V1.20__mva_member_confirmation.sql`

````sql
-- Only provider-acknowledged changes while DDVDBT catches up. Never read upload drafts as members.
CREATE TABLE virtual_account_detail_corp_id.mva_member_confirmation (
    org_id text NOT NULL,
    cif text NOT NULL,
    company text NOT NULL,
    contract_no uuid NOT NULL,
    master_account text NOT NULL,
    member_code text NOT NULL,
    revision uuid NOT NULL UNIQUE,
    action char(1) NOT NULL CHECK (action IN ('A','D')),
    member_name text,
    period text,
    amount numeric,
    submitted text,
    confirmed_at timestamptz NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (org_id, cif, company, contract_no, master_account, member_code)
);
CREATE INDEX mva_confirmation_expiry ON virtual_account_detail_corp_id.mva_member_confirmation (confirmed_at);
DO $grants$
BEGIN
    IF to_regrole('virtual_account_detail_corp_id') IS NOT NULL THEN
        GRANT SELECT, INSERT, UPDATE, DELETE ON virtual_account_detail_corp_id.mva_member_confirmation
            TO virtual_account_detail_corp_id;
    END IF;
END;
$grants$;
````

### `ms-virtual-account-corp/docs/mva-id.md`

````markdown
# Upload Member VA Indonesia

Service ini menerima nomor member yang disediakan perusahaan. Untuk negara ID, MemberUploadController menangani upload dan RegularReportController menyediakan data laporan. Jalur SG untuk opening VA, perubahan tunggal, PayNow, laporan dan listener Kafka tidak didaftarkan.

## Kontrak HTTP

Semua endpoint menggunakan POST, header customer yang berlaku dan entitlement MVA. Gunakan JSON kecuali untuk upload.

| Path | Input dan hasil |
| --- | --- |
| /v1/mva/upload | Multipart dengan company dan file. Respons memuat uploadId, revision, bankReference, customerReference dan status. |
| /v1/mva/list | company wajib. Filter opsional fileName, uploadDate (YYYY-MM-DD Jakarta), origin, status, offset dan size (default 25, maksimum 100). Kirim null atau hilangkan filter untuk semua nilai. |
| /v1/mva/inquiry | uploadId atau transactionRecordGroupId. Filter opsional memberCode, memberName, memberStatus, amount dan status. Respons berisi file, members, notes, audit, workflowHistory dan rejectionReason. Kontrak menggantikan respons inquiry grup SG. |
| /v1/mva/change | uploadId, revision dan tepat satu dari removeMembers (array nomor), note (teks) atau removeNote (UUID). Hanya penulis yang bisa menghapus catatannya. |
| /v1/mva/action/{actionType} | Satu perintah. DELETE dan SUBMIT awal membutuhkan uploadId dan revision. Untuk aksi selanjutnya kirim transactionRecordGroupId dan transactionVersion terkini. AUTH_REJECT membutuhkan reasonForRejection. AUTH_APPROVE mengikuti kebijakan TAC. |
| /v1/mva/bulk/{actionType} | Array 1 sampai 50 perintah dengan uploadId berbeda. Periksa data dan errorCode masing-masing. Keberhasilan satu file tidak dibatalkan jika file lain gagal. |

Format sementara menunggu contoh file resmi. Gunakan TXT UTF-8 tanpa header atau ZIP dengan satu TXT di root. Batas input dan hasil ekstraksi masing-masing 1 MiB. Jumlah baris mengikuti va.batch.create.size. Gunakan kode member unik 10 hingga 19 digit, termasuk nol di depan. Kirim kode perusahaan secara terpisah. Nominal nonnegatif, tanpa pemisah ribuan, maksimal dua desimal.

    nomor|nama|nominal|deskripsi|A

Kolom akhir opsional dengan default A. Provider memperlakukan A sebagai registrasi atau pembaruan member dan D sebagai penghapusan member. DELETE pada draft hanya menghapus file lokal. removeMembers hanya menghapus baris draft dan harus menyisakan minimal satu baris.

## Alur dan referensi

1. Upload dari organisasi tercatat sebagai ORG. UPLOADED dan hasil validasi tercatat di audit. File valid menjadi PROCESSED dan baris berstatus SAVED. File yang gagal parsing tercatat sebagai UPLOAD_FAILED tanpa referensi.
2. Flyway V1.19 memakai constraint harian V1.18. Satu panggilan seq_bank_ref menghasilkan IDMVA + YYMMDD Jakarta + tujuh digit urutan mulai 0000001. customerReference adalah 13 digit setelah IDMVA. Nomor tersimpan di upload dan disalin ke groupDetail. referenceNumber pada grup dan transaction_id ke api-subs memakai bankReference yang sama. Gap urutan dapat terjadi jika penyimpanan gagal.
3. Maker mengirim SUBMIT. Segmen 2 memakai SINGLE_ACCESS. Segmen lain mengikuti policy maker/checker. Bila TAC_REQUIRED, selesaikan TAC lalu ulangi aksi yang sama dengan transactionRecordGroupId, transactionVersion, authorizationTransactionId dan authorizationId dari respons. Jangan unggah ulang.
4. Untuk PENDING_AUTHORIZATION, checker yang berbeda dapat menambah catatan, melakukan AUTH_REJECT atau AUTH_APPROVE. Gunakan versi terbaru setelah setiap aksi. Penolakan dicatat sebagai AUTH_REJECTED.
5. Hanya approval akhir memicu POST /vareguler per member. SUBMITTED_TO_BANK berarti seluruh respons provider sesuai. Status final BMW dan repush belum tersedia di kontrak api-subs. Status baris mengikuti file dan tidak membuktikan hasil posting tiap baris.

## Dependensi operasional

- Sediakan va.regular.base-url, va.regular.success-code, va.regular.not-found-code dan va.regular.bindings melalui konfigurasi deployment. Setiap binding harus memuat orgId, cif, company, masterAccount dan contractNo (UUID) yang unik dan terdaftar. Service menolak mapping kosong atau ambigu. Nomor master juga diperiksa ke portfolio dan entitlement.
- Pastikan mapping workflow CFO untuk MVA dan CREATE, policy MAKER_APPROVER, schema detail, serta routing skip_event_callback sesuai. Service workflow mengambil parameter dari mapping server. Untuk segmen 9, verifikasi aturan Product, InitAcctNo, TxnSrc FILE_UPLOAD dan TxnAmount total nominal pada policy ID. Tidak ada rekening tujuan dalam file ini.
- Setelah timeout, periksa inquiry dengan uploadId. IN_PROGRESS dapat berarti respons workflow belum pasti atau sebagian member sudah terkirim. Bila proses terhenti saat busy, verifikasi task, versi, audit dan hasil per member dengan bankReference sebelum rekonsiliasi manual. Jangan replay batch. Tidak ada endpoint untuk menghapus lock atau mengubah status final secara sepihak.
- Konsumen lama perlu berpindah ke kontrak ini. Batch SG yang tidak mempunyai uploadId tidak ditransisikan melalui endpoint baru.

## Data laporan Regular

Terapkan migrasi ID V1.20 sebelum menerima approval baru. Isi binding server dari Virtual Account Setup yang berlaku. Tambahkan companyName untuk label dan customerType hanya bila jenis nasabah berlaku untuk seluruh perusahaan. Nilai customer_type per member dari provider mendapat prioritas.

- POST /v1/mva/report/company-code/list menerima objek kosong dan mengembalikan pasangan code dan label sesuai organisasi, CIF dan rekening yang boleh diakses.
- POST /v1/mva/report/regular/member-summary menerima {"company":"8888"}. Service membaca /vareguler/getmemberva dan menggabungkan perubahan per member yang telah diakui /vareguler. Respons not-found yang dikenali dianggap daftar kosong. Gangguan provider menggagalkan laporan.
- POST /v1/mva/report/regular/transaction-history menerima {"company":"8888","fromDate":"2026-09-01","toDate":"2026-09-30"}. Service meneruskan rentang ke /vareguler/getreport. Tanpa tanggal, periode Jakarta adalah T-7 sampai T. Batasnya 90 hari inklusif, dalam satu tahun terakhir.

Contoh baris dengan kode member yang berbeda dari kode perusahaan 8888 berikut dapat dipakai untuk upload TXT.

    001234567890|Member Example|12345.00|September|A

Gunakan alur upload, SUBMIT, dan AUTH_APPROVE sesuai matriks workflow. Periksa kembali inquiry untuk revision, transactionRecordGroupId, transactionVersion dan status terbaru. Draft, penolakan dan write tanpa konfirmasi tidak menambah member ke laporan. Pada batch yang terkirim sebagian, hanya baris dengan respons sukses yang cocok dapat muncul sebelum replikasi DDVDBT selesai.

Tabel mva_member_confirmation menyimpan perubahan terakhir per organisasi, CIF, perusahaan, kontrak, rekening dan kode member. Saat summary dibaca, service menghapus konfirmasi yang sudah tercermin di DDVDBT atau berumur lebih dari 24 jam. Instruksi D yang dikonfirmasi menyembunyikan baris lama selama replikasi. Periksa sinkronisasi DDVDBT jika data belum tersedia setelah jangka itu. Waktu tersebut adalah toleransi replikasi lokal.
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberConfirmations.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.va.detail.form.VirtualAccountDto;
import com.ocbc.ms.va.detail.integration.regular.RegularApi.Payload;
import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Member;
import com.ocbc.ms.va.detail.integration.regular.RegularSettings.Binding;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

import java.time.*;
import java.util.*;

import static org.springframework.util.StringUtils.hasText;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class MemberConfirmations {
    private final JdbcTemplate db;

    // A later row may fail after the provider has committed this one.
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void save(Binding b, Payload response, VirtualAccountDto sent) {
        db.update("""
                INSERT INTO virtual_account_detail_corp_id.mva_member_confirmation
                    (org_id,cif,company,contract_no,master_account,member_code,revision,action,member_name,period,amount,submitted)
                VALUES (?,?,?,?,?,?,?,?,?,?,?,?)
                ON CONFLICT (org_id,cif,company,contract_no,master_account,member_code)
                DO UPDATE SET revision = excluded.revision, action = excluded.action, member_name = excluded.member_name,
                    period = excluded.period, amount = excluded.amount, submitted = excluded.submitted,
                    confirmed_at = excluded.confirmed_at
                """, b.orgId(), b.cif(), b.company(), b.contractNo(), b.masterAccount(), response.number(),
                UUID.randomUUID(), response.status(), hasText(response.name()) ? response.name() : sent.getAccountName(),
                response.description() == null ? sent.getBillDescription() : response.description(),
                response.amount() == null ? sent.getBillAmount() : response.amount(), response.submitted());
    }

    record Change(UUID revision, boolean deleted, Member member) {}

    List<Member> merge(Binding b, List<Payload> snapshot) {
        Map<String, Member> members = new LinkedHashMap<>();
        for (Payload row : snapshot) {
            if (!"D".equals(row.status())) {
                members.put(row.number(), new Member(b.label(), row.number(), row.name(), row.description(),
                        row.amount(), row.submitted(), hasText(row.customerType()) ? row.customerType() : b.customerType()));
            }
        }
        db.update("""
                DELETE FROM virtual_account_detail_corp_id.mva_member_confirmation
                WHERE confirmed_at < now() - interval '24 hours'
                """);
        var changes = db.query("""
                SELECT revision, action, member_code, member_name, period, amount, submitted
                FROM virtual_account_detail_corp_id.mva_member_confirmation
                WHERE org_id = ? AND cif = ? AND company = ? AND contract_no = ? AND master_account = ?
                ORDER BY confirmed_at, member_code
                """, (rs, i) -> new Change(rs.getObject("revision", UUID.class), "D".equals(rs.getString("action")),
                new Member(b.label(), rs.getString("member_code"), rs.getString("member_name"), rs.getString("period"),
                        rs.getBigDecimal("amount"), rs.getString("submitted"), b.customerType())),
                b.orgId(), b.cif(), b.company(), b.contractNo(), b.masterAccount());
        for (var change : changes) {
            if (apply(members, change)) {
                // Compare the revision so a concurrent approval cannot be removed.
                db.update("DELETE FROM virtual_account_detail_corp_id.mva_member_confirmation WHERE revision = ?",
                        change.revision());
            }
        }
        return List.copyOf(members.values());
    }

    static boolean apply(Map<String, Member> members, Change change) {
        Member updated = change.member();
        Member current = members.get(updated.memberCode());
        LocalDateTime incoming = timestamp(updated.submitted());
        LocalDateTime remote = current == null ? null : timestamp(current.submitted());
        if (remote != null && incoming != null && remote.isAfter(incoming)) return true;
        if (change.deleted()) return members.remove(updated.memberCode()) == null;
        if (current != null && Objects.equals(current.memberName(), updated.memberName())
                && Objects.equals(current.period(), updated.period()) && current.amount() != null
                && current.amount().compareTo(updated.amount()) == 0 && hasText(current.submitted())
                && (!hasText(updated.submitted()) || current.submitted().equals(updated.submitted())
                    || remote != null && remote.equals(incoming))) {
            return true;
        }
        if (current != null && hasText(current.customerType())) {
            updated = new Member(updated.company(), updated.memberCode(), updated.memberName(), updated.period(),
                    updated.amount(), updated.submitted(), current.customerType());
        }
        members.put(updated.memberCode(), updated);
        return false;
    }

    private static LocalDateTime timestamp(String raw) {
        if (!hasText(raw)) return null;
        String value = raw.strip().replace(' ', 'T');
        try {
            return OffsetDateTime.parse(value).atZoneSameInstant(ZoneId.of("Asia/Jakarta")).toLocalDateTime();
        } catch (DateTimeException ignored) {
            try {
                return LocalDateTime.parse(value);
            } catch (DateTimeException unknown) {
                return null;
            }
        }
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/MemberUploads.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.lib.its.model.enums.TransactionGroupStatusType;
import com.ocbc.ms.va.detail.config.VAMSConfig;
import com.ocbc.ms.va.detail.enums.WorkflowActionEnum;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.form.VirtualAccountBatchCreateForm;
import com.ocbc.ms.va.detail.form.VirtualAccountDto;
import com.ocbc.ms.va.detail.service.helper.AccountHelper;
import com.ocbc.ms.va.detail.service.helper.ReferenceNumberHelper;
import com.ocbc.ms.va.detail.service.helper.CustomerEntitlementHelper;
import com.ocbc.ms.va.detail.service.workflow.pre.BatchCreateVirtualAccountService;
import com.ocbc.ms.va.detail.util.JsonUtil;
import com.ocbc.ms.va.detail.vo.TransactionGroupVO;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import tools.jackson.core.type.TypeReference;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.OffsetDateTime;
import java.util.*;

import static com.ocbc.ms.va.detail.constant.Constant.MANAGE_VIRTUAL_ACCOUNT;
import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
import static com.ocbc.ms.va.detail.enums.WorkflowActionEnum.*;
import static org.springframework.util.StringUtils.hasText;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class MemberUploads {
    private final RegularSettings settings;
    private final AccountHelper accounts;
    private final CustomerEntitlementHelper entitlement;
    private final BatchCreateVirtualAccountService workflow;
    private final VAMSConfig limits;
    private final JdbcTemplate db;
    private final ReferenceNumberHelper references;

    public record Filter(String company, String fileName, LocalDate uploadDate, String origin, String status,
                         int offset, int size) {}
    public record Lookup(UUID uploadId, UUID transactionRecordGroupId, String memberCode, String memberName,
                         String memberStatus, BigDecimal amount, String status) {}
    public record Action(UUID uploadId, UUID transactionRecordGroupId, Integer revision, Integer transactionVersion,
                         String reasonForRejection, String authorizationTransactionId, String authorizationId) {}
    public record Change(UUID uploadId, Integer revision, List<String> removeMembers, String note, UUID removeNote) {}
    public record Result(UUID uploadId, UUID transactionRecordGroupId, TransactionGroupVO data, String errorCode) {}
    public record Summary(UUID uploadId, String company, String orgId, String fileName, String origin,
                          OffsetDateTime uploaded, String maker, int totalItems, int revision, String status,
                          UUID transactionRecordGroupId, String bankReference, String customerReference, int transactionVersion,
                          String workflowStatus, UUID workflowTaskId, boolean busy) {}
    public record Note(UUID id, String author, OffsetDateTime time, String text) {}
    public record View(Summary file, List<VirtualAccountDto> members, List<Note> notes, List<?> audit,
                       List<?> workflowHistory, String rejectionReason) {}
    private record Upload(Summary file, UUID contract, List<VirtualAccountDto> members, List<Note> notes,
                          List<?> audit, List<?> history, String reason) {}

    // Read the persisted workflow result directly, including after an interrupted HTTP response.
    private static final String FILES = """
            SELECT u.id, u.company, u.org_id, u.file_name, u.origin, u.uploaded, u.maker, u.revision, u.busy,
                   jsonb_array_length(u.members) AS total, g.id AS group_id, u.bank_reference, u.customer_reference,
                   g.group_detail ->> 'transactionVersion' AS txn_version,
                   g.group_detail ->> 'workflowStatus' AS workflow_status,
                   (g.group_detail ->> 'workflowTaskId')::uuid AS task_id,
                   CASE WHEN g.id IS NULL THEN u.stage
                        WHEN g.status::text = '%s' THEN 'SUBMITTED_TO_BANK'
                        WHEN g.status::text = '%s' THEN 'IN_PROGRESS'
                        WHEN g.status::text = '%s' THEN 'REJECTED'
                        WHEN g.group_detail ->> 'workflowStatus' = 'REJECTED' THEN 'AUTH_REJECTED'
                        WHEN g.group_detail ->> 'workflowStatus' IN ('PENDING_APPROVAL','PENDING_VERIFICATION')
                            THEN 'PENDING_AUTHORIZATION'
                        WHEN g.group_detail ->> 'workflowStatus' IN ('APPROVAL_IN_PROGRESS','APPROVED','SUBMITTED_TO_BANK')
                            THEN 'AUTHORIZED'
                        ELSE 'SAVED' END AS file_status
            """.formatted(TransactionGroupStatusType.SUCCESSFUL.getValue(), TransactionGroupStatusType.PROCESSING.getValue(),
            TransactionGroupStatusType.UNSUCCESSFUL.getValue());
    private static final String SOURCE = """
             FROM virtual_account_detail_corp_id.mva_upload u
             LEFT JOIN virtual_account_detail_corp_id.t_trx_record_group g
               ON g.group_type = 'MVA' AND g.group_detail ->> 'uploadId' = u.id::text
              AND g.cust_id = u.org_id AND g.cif_no = u.cif
              AND g.group_detail ->> 'transactionTaskType' = 'VA_BATCH_CREATE'
              AND g.group_detail ->> 'customerCode' = u.company
             WHERE u.org_id = ? AND u.cif = ?
            """;

    private static Summary summary(java.sql.ResultSet rs) throws java.sql.SQLException {
        return new Summary(rs.getObject("id", UUID.class), rs.getString("company"), rs.getString("org_id"),
                rs.getString("file_name"), rs.getString("origin"), rs.getObject("uploaded", OffsetDateTime.class),
                rs.getString("maker"), rs.getInt("total"), rs.getInt("revision"), rs.getString("file_status"),
                rs.getObject("group_id", UUID.class), rs.getString("bank_reference"), rs.getString("customer_reference"), rs.getInt("txn_version"),
                rs.getString("workflow_status"), rs.getObject("task_id", UUID.class), rs.getBoolean("busy"));
    }

    private RegularSettings.Binding access(RequestHeader h, String company) {
        var binding = settings.company(h, company);
        if (!hasText(h.getLoginId()) || !binding.masterAccount().equals(
                accounts.matchMasterAccountNo(h, RegularClient.masters(binding)))) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        return binding;
    }

    public List<Summary> list(RequestHeader h, Filter f) {
        var binding = access(h, f.company());
        if (f.offset() < 0 || f.size() < 0 || f.size() > 100) throw invalid();
        return db.query("SELECT * FROM (" + FILES + SOURCE + """
                 AND u.company = ? AND u.contract_no = ?) files
                 WHERE strpos(lower(file_name), lower(?)) > 0
                   AND (uploaded AT TIME ZONE 'Asia/Jakarta')::date = coalesce(?::date, (uploaded AT TIME ZONE 'Asia/Jakarta')::date)
                   AND origin = coalesce(?, origin) AND file_status = coalesce(?, file_status)
                 ORDER BY uploaded DESC, id LIMIT ? OFFSET ?
                """, (rs, i) -> summary(rs), h.getOrgId(), h.getCifNo(), f.company(), binding.contractNo(),
                Objects.toString(f.fileName(), ""), f.uploadDate(), f.origin(), f.status(),
                f.size() == 0 ? 25 : f.size(), f.offset());
    }

    private Upload load(RequestHeader h, UUID id, UUID group) {
        if (id == null && group == null) throw invalid();
        String condition = id == null ? " AND g.id = ?" : " AND u.id = ?";
        var files = db.query(FILES + """
                , u.contract_no, u.members, u.notes, u.audit,
                  coalesce(g.group_detail ->> 'workflowHistoryList', '[]') AS history,
                  g.group_detail ->> 'reasonForRejection' AS reason
                """ + SOURCE + condition, (rs, i) -> new Upload(summary(rs), rs.getObject("contract_no", UUID.class),
                JsonUtil.parseObject(rs.getString("members"), new TypeReference<List<VirtualAccountDto>>() {}),
                JsonUtil.parseObject(rs.getString("notes"), new TypeReference<List<Note>>() {}),
                JsonUtil.parseObject(rs.getString("audit"), List.class),
                JsonUtil.parseObject(rs.getString("history"), List.class), rs.getString("reason")),
                h.getOrgId(), h.getCifNo(), id == null ? group : id);
        if (files.size() != 1) throw new BusinessException(RECORD_NOT_FOUND);
        Upload upload = files.getFirst();
        if (!access(h, upload.file.company()).contractNo().equals(upload.contract)
                || group != null && !group.equals(upload.file.transactionRecordGroupId())) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        return upload;
    }

    public View view(RequestHeader h, Lookup q) {
        Upload u = load(h, q.uploadId(), q.transactionRecordGroupId());
        String status = u.file.status().equals("PROCESSED") ? "SAVED" : u.file.status();
        var rows = u.members.stream().filter(r -> contains(r.getAccountNo(), q.memberCode())
                && contains(r.getAccountName(), q.memberName())
                && (q.amount() == null || r.getBillAmount().compareTo(q.amount()) == 0)
                && (q.memberStatus() == null || q.memberStatus().equals(r.getMemberStatus()))
                && (q.status() == null || q.status().equals(status))).toList();
        return new View(u.file, rows, u.notes, u.audit, u.history, u.reason);
    }

    private static boolean contains(String value, String query) {
        return !hasText(query) || value.toLowerCase(Locale.ROOT).contains(query.toLowerCase(Locale.ROOT));
    }

    public Summary upload(RequestHeader h, String company, String name, byte[] data) {
        entitlement.checkMVAMakerRole(h, NO_ACCESS_SUBMIT_VA_ERROR);
        var binding = access(h, company);
        if (!MemberFile.validName(name)) throw invalid();
        UUID id = UUID.randomUUID();
        List<VirtualAccountDto> rows;
        try {
            rows = MemberFile.parse(name, data, limits.getBatchCreateSize());
        } catch (BusinessException ex) {
            insert(h, binding, id, name, List.of(), "UPLOAD_FAILED");
            throw ex;
        }
        insert(h, binding, id, name, rows, "PROCESSED");
        return db.queryForObject(FILES + SOURCE + " AND u.id = ?", (rs, i) -> summary(rs),
                h.getOrgId(), h.getCifNo(), id);
    }

    private void insert(RequestHeader h, RegularSettings.Binding binding, UUID id, String name,
                        List<VirtualAccountDto> rows, String stage) {
        db.update("""
                INSERT INTO virtual_account_detail_corp_id.mva_upload
                    (id, org_id, cif, company, contract_no, maker, file_name, stage, members, audit, bank_reference)
                VALUES (?,?,?,?,?,?,?,?,?::jsonb,?::jsonb,?)
                """, id, h.getOrgId(), h.getCifNo(), binding.company(), binding.contractNo(), h.getLoginId(),
                name, stage, JsonUtil.toJsonString(rows), event(h, "UPLOADED", stage),
                rows.isEmpty() ? null : references.getReferenceNoByChannel(h.getSourceId(), h.getSourceCountry(),
                        MANAGE_VIRTUAL_ACCOUNT, false));
    }

    private static String event(RequestHeader h, String... actions) {
        return JsonUtil.toJsonString(Arrays.stream(actions).map(action ->
                Map.of("action", action, "actor", h.getLoginId(), "time", OffsetDateTime.now().toString())).toList());
    }

    private static void maker(RequestHeader h, Summary file) {
        if (!file.maker().equalsIgnoreCase(h.getLoginId())) throw new BusinessException(NO_ACCESS_MVA_ERROR);
    }

    public Summary change(RequestHeader h, Change change) {
        Upload u = load(h, change.uploadId(), null);
        Summary file = u.file;
        if (file.busy() || !Objects.equals(change.revision(), file.revision())) throw stale();
        boolean pending = file.status().equals("PENDING_AUTHORIZATION");
        if (pending) {
            entitlement.checkMVACheckerRole(h, NO_ACCESS_APPROVAL_VA_ERROR);
            if (file.maker().equalsIgnoreCase(h.getLoginId())) throw new BusinessException(NO_ACCESS_MVA_ERROR);
        } else {
            maker(h, file);
            entitlement.checkMVAMakerRole(h, NO_ACCESS_SUBMIT_VA_ERROR);
            if (!file.status().equals("PROCESSED")) throw stale();
        }
        String action;
        if (change.removeMembers() != null && change.note() == null && change.removeNote() == null && !pending) {
            entitlement.validateCustomerAccountFunction(h, MANAGE_VIRTUAL_ACCOUNT,
                    List.of(settings.company(h, file.company()).masterAccount()), SUBMIT);
            var remove = new HashSet<>(change.removeMembers());
            int count = u.members.size();
            u.members.removeIf(r -> remove.contains(r.getAccountNo()));
            if (remove.isEmpty() || u.members.isEmpty() || count - u.members.size() != remove.size()) throw invalid();
            action = "DELETE_MEMBERS";
        } else if (change.removeMembers() == null && change.removeNote() == null && hasText(change.note())
                && change.note().length() <= 1000 && u.notes.size() < 100) {
            u.notes.add(new Note(UUID.randomUUID(), h.getLoginId(), OffsetDateTime.now(), change.note().strip()));
            action = "ADD_NOTE";
        } else if (change.removeMembers() == null && change.note() == null && change.removeNote() != null
                && u.notes.removeIf(n -> n.id().equals(change.removeNote()) && n.author().equalsIgnoreCase(h.getLoginId()))) {
            action = "DELETE_NOTE";
        } else throw invalid();
        update(h, u, "PROCESSED", action, false);
        return db.queryForObject(FILES + SOURCE + " AND u.id = ?", (rs, i) -> summary(rs),
                h.getOrgId(), h.getCifNo(), file.uploadId());
    }

    private void update(RequestHeader h, Upload u, String stage, String action, boolean busy) {
        int changed = db.update("""
                UPDATE virtual_account_detail_corp_id.mva_upload
                   SET members = ?::jsonb, notes = ?::jsonb, audit = audit || ?::jsonb, stage = ?,
                       busy = ?, revision = revision + 1
                 WHERE id = ? AND revision = ? AND NOT busy AND stage = 'PROCESSED'
                """, JsonUtil.toJsonString(u.members), JsonUtil.toJsonString(u.notes), event(h, action), stage,
                busy, u.file.uploadId(), u.file.revision());
        if (changed != 1) throw stale();
    }

    private static BusinessException stale() {
        return new BusinessException(RECORD_UPDATED_BY_OTHER_USER);
    }

    private static BusinessException invalid() {
        return new BusinessException(PARAM_VALID_ERROR);
    }

    public List<Result> bulk(RequestHeader h, WorkflowActionEnum action, List<Action> commands) {
        if (commands == null || commands.isEmpty() || commands.size() > 50 || commands.stream().anyMatch(Objects::isNull)
                || commands.stream().anyMatch(c -> c.uploadId() == null)
                || commands.stream().map(Action::uploadId).distinct().count() != commands.size()) throw invalid();
        List<Result> results = new ArrayList<>();
        for (Action command : commands) {
            try {
                TransactionGroupVO data = act(h, action, command);
                results.add(new Result(command.uploadId(), data == null ? null : data.getTransactionRecordGroupId(), data, null));
            } catch (BusinessException ex) {
                results.add(new Result(command.uploadId(), command.transactionRecordGroupId(), null, ex.getCode()));
            } catch (RuntimeException ex) {
                // The remote service may have accepted this action. Inquire before any further action.
                results.add(new Result(command.uploadId(), command.transactionRecordGroupId(), null, "INQUIRY_REQUIRED"));
            }
        }
        return results;
    }

    public TransactionGroupVO act(RequestHeader h, WorkflowActionEnum action, Action cmd) {
        Upload u = load(h, cmd.uploadId(), cmd.transactionRecordGroupId());
        Summary file = u.file;
        boolean first = file.transactionRecordGroupId() == null;
        if (file.busy() || (first && !Objects.equals(cmd.revision(), file.revision()))
                || (!first && !Objects.equals(cmd.transactionVersion(), file.transactionVersion()))) throw stale();
        if (first && (hasText(cmd.authorizationTransactionId()) || hasText(cmd.authorizationId()))) throw invalid();
        if (action == DELETE || action == SUBMIT) {
            maker(h, file);
            entitlement.checkMVAMakerRole(h, NO_ACCESS_SUBMIT_VA_ERROR);
            boolean editable = first ? file.status().equals("PROCESSED")
                    : "DRAFT".equals(file.workflowStatus()) && file.status().equals("SAVED");
            if (!editable) throw stale();
            if (action == DELETE) {
                if (!first) throw stale();
                update(h, u, "DELETED", "DELETE", false);
                return null;
            }
        } else if (action == AUTH_APPROVE || action == AUTH_REJECT) {
            if (!file.status().equals("PENDING_AUTHORIZATION") || file.maker().equalsIgnoreCase(h.getLoginId())) {
                throw new BusinessException(NO_ACCESS_MVA_ERROR);
            }
            entitlement.checkMVACheckerRole(h, NO_ACCESS_APPROVAL_VA_ERROR);
            if (action == AUTH_REJECT && (!hasText(cmd.reasonForRejection())
                    || cmd.reasonForRejection().length() > 1000)) throw invalid();
        } else throw new BusinessException(NO_SUPPORT_ACTION_ERROR);

        if (hasText(cmd.authorizationId()) != hasText(cmd.authorizationTransactionId())
                || action == AUTH_REJECT && hasText(cmd.authorizationId())) throw invalid();
        var form = new VirtualAccountBatchCreateForm();
        form.setUploadId(file.uploadId());
        form.setBankReference(file.bankReference());
        form.setCustomerReference(file.customerReference());
        form.setCustomerCode(file.company());
        form.setFileName(file.fileName());
        form.setVirtualAccountDtoList(u.members);
        form.setWorkflowAction(action);
        if (!first) form.setTransactionRecordGroupId(file.transactionRecordGroupId().toString());
        form.setTransactionVersion(file.transactionVersion());
        form.setAuthorizationTransactionId(cmd.authorizationTransactionId());
        form.setAuthorizationId(cmd.authorizationId());
        if (action == AUTH_REJECT) form.setReasonForRejection(cmd.reasonForRejection());
        var binding = settings.company(h, file.company());
        entitlement.validateCustomerAccountFunction(h, MANAGE_VIRTUAL_ACCOUNT, List.of(binding.masterAccount()), action);

        // Claim in a short statement. Do not hold a DB transaction across TAC, workflow or member posting.
        update(h, u, "PROCESSED", action.name() + "_REQUESTED", true);
        try {
            return workflow.process(h, form);
        } finally {
            db.update("UPDATE virtual_account_detail_corp_id.mva_upload SET busy = false WHERE id = ? AND revision = ?",
                    file.uploadId(), file.revision() + 1);
        }
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularApi.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.fasterxml.jackson.annotation.JsonAlias;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.enums.ErrorCodeEnum;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.exceptions.UnconfirmedVAOperationException;
import com.ocbc.ms.va.detail.util.HttpHeadersUtil;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpMethod;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.UUID;

import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
import static org.springframework.util.StringUtils.hasText;

@Component
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class RegularApi {
    private final RestTemplate http;
    private final RegularSettings settings;

    public RegularApi(@Qualifier("customRestTemplate") RestTemplate http, RegularSettings settings) {
        this.http = http;
        this.settings = settings;
    }

    @JsonIgnoreProperties(ignoreUnknown = true)
    record Envelope(@JsonProperty("response_code") @JsonAlias("responseCode") String code, Payload data) {}

    @JsonIgnoreProperties(ignoreUnknown = true)
    record Payload(@JsonProperty("org_cd") String org, @JsonProperty("usr_cd") String user,
                   @JsonProperty("kode_perusahaan") String company, @JsonProperty("virtual_account_no") String number,
                   @JsonProperty("virtual_account_name") String name, @JsonProperty("bill_amount") BigDecimal amount,
                   @JsonProperty("bill_description") String description, @JsonProperty("status_debitur") String status,
                   @JsonProperty("submit_date") String submitted, String currency,
                   @JsonProperty("customer_type") String customerType, @JsonProperty("total_rows") Integer total,
                   List<Payload> list, List<Payment> details) {}

    @JsonIgnoreProperties(ignoreUnknown = true)
    record Payment(@JsonProperty("kode_perusahaan") String company, @JsonProperty("va_number") String number,
                   @JsonProperty("va_name") String name, @JsonProperty("account_no") String account,
                   @JsonProperty("reference_number") String reference, @JsonProperty("transaction_date") String date,
                   @JsonProperty("transaction_type") String type, BigDecimal amount,
                   String remark1, String remark2, String remark3, String channel,
                   @JsonProperty("transaction_code") String transactionCode,
                   @JsonProperty("transaction_description") String description) {}

    enum Operation {
        INQUIRY("/inquiry", VA_ACCOUNTS_INQUIRE_ERROR),
        MEMBERS("/getmemberva", VA_ACCOUNTS_RETRIEVE_ERROR),
        REPORT("/getreport", VA_TRANSACTIONS_LIST_ERROR),
        WRITE("", VA_ACCOUNTS_MANAGE_ERROR);

        final String path;
        final ErrorCodeEnum error;

        Operation(String path, ErrorCodeEnum error) {
            this.path = path;
            this.error = error;
        }
    }

    Payload call(RequestHeader header, Operation operation, String company, Map<String, Object> fields, String reference) {
        settings.company(header, company);
        String login = header.getLoginId();
        if (!hasText(login) || !hasText(header.getSourceId())) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        var body = new HashMap<>(fields);
        body.put("org_cd", header.getOrgId());
        body.put("usr_cd", login);
        body.put("kode_perusahaan", company);
        String requestId = UUID.randomUUID().toString();
        var metadata = Map.of("channel", header.getSourceId(), "request_id", requestId,
                "transaction_id", hasText(reference) ? reference : requestId,
                "session_id", hasText(header.getSessionId()) ? header.getSessionId() : requestId);
        var entity = new HttpEntity<>(Map.of("request_header", metadata, "request_payload", body),
                HttpHeadersUtil.getCommonHttpHeader(header));
        String url = settings.getBaseUrl().replaceAll("/+$", "") + "/vareguler" + operation.path;
        Envelope envelope;
        try {
            var response = http.exchange(url, HttpMethod.POST, entity, Envelope.class);
            envelope = response.getStatusCode().value() == 200 ? response.getBody() : null;
        } catch (RuntimeException ex) {
            throw uncertain(operation);
        }
        if (envelope == null || !hasText(envelope.code())) {
            throw uncertain(operation);
        }
        if (!settings.getSuccessCode().equals(envelope.code())) {
            if (settings.getNotFoundCode().equals(envelope.code()) && operation != Operation.WRITE) {
                return null;
            }
            // A provider error can also occur after the upstream write but before its local save.
            throw uncertain(operation);
        }
        Payload data = envelope.data();
        if (data == null || !header.getOrgId().equals(data.org()) || !login.equals(data.user())) {
            throw uncertain(operation);
        }
        return data;
    }

    private BusinessException uncertain(Operation operation) {
        return operation == Operation.WRITE ? new UnconfirmedVAOperationException(operation.error)
                : new BusinessException(operation.error);
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularMembers.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.enums.EntityType;
import com.ocbc.ms.va.detail.enums.VirtualAccountStatusEnum;
import com.ocbc.ms.va.detail.enums.TransactionTaskTypeEnum;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.exceptions.UnconfirmedVAOperationException;
import com.ocbc.ms.va.detail.form.VirtualAccountDto;
import com.ocbc.ms.va.detail.integration.regular.RegularApi.Payload;
import com.ocbc.ms.va.detail.model.response.VirtualAccountDtoResponse;
import com.ocbc.ms.va.detail.service.helper.AccountHelper;
import com.ocbc.ms.va.detail.vo.VirtualAccountVO;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Service;

import java.util.*;

import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
import static com.ocbc.ms.va.detail.enums.TransactionTaskTypeEnum.*;
import static com.ocbc.ms.va.detail.integration.regular.RegularApi.Operation.*;
import static org.springframework.util.StringUtils.hasText;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class RegularMembers {
    private final RegularApi api;
    private final RegularSettings settings;
    private final AccountHelper accounts;
    private final MemberConfirmations confirmations;

    Payload inquiry(RequestHeader header, String company, String number) {
        Payload row = api.call(header, INQUIRY, company, Map.of("virtual_account_no", number), null);
        if (row != null && (!company.equals(row.company()) || !number.equals(row.number()))) {
            throw new BusinessException(VA_ACCOUNTS_INQUIRE_ERROR);
        }
        return row;
    }

    List<Payload> list(RequestHeader header, String company, List<String> requested) {
        Payload data = api.call(header, MEMBERS, company, Map.of(), null);
        if (data == null) {
            return List.of();
        }
        if (data.list() == null || (data.total() != null && data.total() != data.list().size())
                || data.list().stream().anyMatch(row -> row == null
                || !company.equals(row.company()) || !hasText(row.number()))) {
            throw new BusinessException(VA_ACCOUNTS_RETRIEVE_ERROR);
        }
        if (requested == null || requested.isEmpty()) {
            return data.list();
        }
        Set<String> filter = new HashSet<>(requested);
        return data.list().stream().filter(row -> filter.contains(row.number())).toList();
    }

    public static void validate(List<VirtualAccountDto> rows, boolean deleting) {
        Set<String> seen = new HashSet<>();
        if (rows == null || rows.isEmpty()) {
            throw new BusinessException(PARAM_MISSING_ERROR);
        }
        for (var row : rows) {
            if (row == null || !hasText(row.getAccountNo()) || !row.getAccountNo().matches("[0-9]{10,19}")
                    || !seen.add(row.getAccountNo())
                    || (!deleting && (!hasText(row.getAccountName()) || row.getBillAmount() == null
                    || row.getBillAmount().signum() < 0 || !hasText(row.getBillDescription())
                    || row.getEntityType() != EntityType.NORMAL || row.getIndividualDetail() != null
                    || row.getCorporateDetail() != null || row.getStructuredAddress() != null))) {
                throw new BusinessException(PARAM_VALID_ERROR);
            }
        }
    }

    // api-subs registers or updates a member supplied by the company. It never allocates a number here.
    public List<VirtualAccountVO> execute(RequestHeader header, String company, UUID contractNo, String master,
                                          String reference, TransactionTaskTypeEnum task, List<VirtualAccountDto> rows) {
        var binding = settings.company(header, company);
        if (task != VA_BATCH_CREATE || !binding.contractNo().equals(contractNo)
                || !binding.masterAccount().equals(master) || !hasText(reference)
                || !master.equals(accounts.matchMasterAccountNo(header, RegularClient.masters(binding)))) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        validate(rows, false);
        for (var row : rows) {
            if (!("A".equals(row.getMemberStatus()) || "D".equals(row.getMemberStatus()))) {
                throw new BusinessException(PARAM_VALID_ERROR);
            }
            if ("D".equals(row.getMemberStatus()) && inquiry(header, company, row.getAccountNo()) == null) {
                throw new BusinessException(VA_ACCOUNTS_NOT_EXISTS_ERROR);
            }
        }
        List<VirtualAccountVO> results = new ArrayList<>();
        for (var row : rows) {
            String status = row.getMemberStatus();
            var command = Map.<String, Object>of("virtual_account_no", row.getAccountNo(),
                    "virtual_account_name", row.getAccountName(), "bill_amount", row.getBillAmount(),
                    "bill_description", row.getBillDescription(), "status_debitur", status);
            try {
                Payload result = api.call(header, WRITE, company, command, reference);
                if (!company.equals(result.company()) || !row.getAccountNo().equals(result.number())
                        || !status.equals(result.status())) {
                    throw new UnconfirmedVAOperationException(VA_ACCOUNTS_MANAGE_ERROR);
                }
                confirmations.save(binding, result, row);
                results.add(view(result));
            } catch (RuntimeException ex) {
                // Some members may already be committed. Never automatically replay the batch.
                throw new UnconfirmedVAOperationException(VA_ACCOUNTS_MANAGE_ERROR);
            }
        }
        return results;
    }

    static VirtualAccountDtoResponse account(Payload row, RegularSettings.Binding binding) {
        var dto = new VirtualAccountDtoResponse();
        dto.setAccountNo(row.number());
        dto.setAccountName(row.name());
        dto.setCreatedDate(row.submitted());
        dto.setMasterAccountNo(binding.masterAccount());
        dto.setContractNo(binding.contractNo());
        dto.setStatus(status(row));
        dto.setDebtorStatus(row.status());
        dto.setBillAmount(row.amount());
        dto.setBillDescription(row.description());
        dto.setCurrency(row.currency());
        return dto;
    }

    static VirtualAccountVO view(Payload row) {
        return VirtualAccountVO.builder().accountNo(row.number()).accountName(row.name())
                .status(status(row)).vaStatus(VirtualAccountStatusEnum.getDescriptionByCode(status(row)))
                .debtorStatus(row.status()).createdDate(row.submitted())
                .billAmount(row.amount()).billDescription(row.description()).currency(row.currency()).build();
    }

    static String status(Payload row) {
        return "A".equals(row.status()) ? "N" : row.status();
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReportData.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.service.helper.AccountHelper;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.ZoneId;
import java.util.*;

import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
import static org.springframework.util.StringUtils.hasText;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class RegularReportData {
    private static final ZoneId JAKARTA = ZoneId.of("Asia/Jakarta");
    private final RegularSettings settings;
    private final AccountHelper accounts;
    private final RegularReports reports;
    private final RegularMembers members;
    private final MemberConfirmations confirmations;

    public record Company(String code, String label) {}
    public record Filter(String company, String fromDate, String toDate) {}
    public record Member(String company, String memberCode, String memberName, String period,
                         BigDecimal amount, String submitted, String customerType) {}
    public record Transaction(String date, String channel, String transactionType, String vaNumber, String memberName,
                              String remark1, String remark2, String remark3, BigDecimal amount) {}

    public List<Company> companies(RequestHeader header) {
        var visible = settings.visible(header);
        var masters = accounts.getMasterAccountList(header,
                visible.stream().map(RegularSettings.Binding::masterAccount).distinct().toList());
        if (masters == null) return List.of();
        Set<String> entitled = new HashSet<>();
        masters.forEach(account -> entitled.add(account.getAccountNo()));
        return visible.stream().filter(b -> entitled.contains(b.masterAccount()))
                .map(b -> new Company(b.company(), b.label())).sorted(Comparator.comparing(Company::code)).toList();
    }

    public List<Member> summary(RequestHeader header, Filter filter) {
        var binding = reports.authorized(header, filter.company());
        if (hasText(filter.fromDate()) || hasText(filter.toDate())) throw new BusinessException(PARAM_VALID_ERROR);
        return confirmations.merge(binding, members.list(header, binding.company(), null));
    }

    record Range(LocalDate from, LocalDate to) {}

    static Range range(Filter filter, LocalDate today) {
        LocalDate from = hasText(filter.fromDate()) ? RegularReports.date(filter.fromDate()) : today.minusDays(7);
        LocalDate to = hasText(filter.toDate()) ? RegularReports.date(filter.toDate()) : today;
        if (from.isBefore(today.minusYears(1)) || to.isAfter(today) || to.isBefore(from)
                || to.isAfter(from.plusDays(89))) throw new BusinessException(PARAM_VALID_ERROR);
        return new Range(from, to);
    }

    public List<Transaction> history(RequestHeader header, Filter filter) {
        var binding = reports.authorized(header, filter.company());
        Range range = range(filter, LocalDate.now(JAKARTA));
        return reports.payments(header, binding.company(), range.from(), range.to(), null).stream()
                .map(row -> transaction(binding.company(), row)).toList();
    }

    static Transaction transaction(String company, RegularApi.Payment row) {
        // DDVDET.VATRVAAC already contains the company and member code.
        String number = row.number().strip();
        if (!number.startsWith("VA")) number = "VA" + number;
        if (!number.startsWith("VA" + company) || !number.matches("VA[0-9]+")
                || number.length() <= company.length() + 2 || !hasText(row.date()) || row.amount() == null) {
            throw new BusinessException(VA_TRANSACTIONS_LIST_ERROR);
        }
        String type = row.transactionCode();
        if (hasText(row.description())) type = hasText(type) ? type + " - " + row.description() : row.description();
        // Some providers send VATRCTYP (ISO currency) as transaction_type.
        if (!hasText(type) && hasText(row.type()) && !currency(row.type())) type = row.type();
        return new Transaction(row.date(), row.channel(), type, number, row.name(),
                row.remark1(), row.remark2(), row.remark3(), row.amount());
    }

    private static boolean currency(String value) {
        try {
            Currency.getInstance(value.strip().toUpperCase(Locale.ROOT));
            return true;
        } catch (IllegalArgumentException ignored) {
            return false;
        }
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularReports.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.enums.VirtualAccountStatusEnum;
import com.ocbc.ms.va.detail.form.CustomerCodeAccountDTO;
import com.ocbc.ms.va.detail.form.VABalanceRequest;
import com.ocbc.ms.va.detail.integration.regular.RegularApi.Payload;
import com.ocbc.ms.va.detail.integration.regular.RegularApi.Payment;
import com.ocbc.ms.va.detail.model.request.*;
import com.ocbc.ms.va.detail.model.response.AccountRetrievePageResponse;
import com.ocbc.ms.va.detail.model.response.TransSummaryPageResponse;
import com.ocbc.ms.va.detail.model.response.TransactionDownloadResponse;
import com.ocbc.ms.va.detail.service.helper.AccountHelper;
import com.ocbc.ms.va.detail.vo.*;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Service;

import java.time.DateTimeException;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.*;
import java.util.stream.Collectors;

import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.*;
import static org.springframework.util.StringUtils.hasText;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class RegularReports {
    private final RegularSettings settings;
    private final RegularMembers members;
    private final AccountHelper accounts;
    private final RegularApi api;

    RegularSettings.Binding authorized(RequestHeader header, String company) {
        var binding = settings.company(header, company);
        if (!binding.masterAccount().equals(accounts.matchMasterAccountNo(header, RegularClient.masters(binding)))) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        return binding;
    }

    public VirtualAccountVO inquiry(RequestHeader header, String company, String number) {
        authorized(header, company);
        if (!hasText(number)) {
            throw new BusinessException(PARAM_MISSING_ERROR);
        }
        Payload row = members.inquiry(header, company, number);
        if (row == null) {
            throw new BusinessException(VA_ACCOUNTS_NOT_EXISTS_ERROR);
        }
        return RegularMembers.view(row);
    }

    AccountRetrievePageResponse accounts(RequestHeader header, AccountRetrievePageRequest request) {
        var binding = settings.company(header, request.getCustomerCode());
        var filter = request.getFilter();
        String search = filter == null ? null : filter.getAccountNo();
        var rows = members.list(header, binding.company(), null).stream()
                .filter(row -> filter == null || filter.getStatusList() == null
                        || filter.getStatusList().contains(RegularMembers.status(row)))
                .filter(row -> !hasText(search) || row.number().contains(search)
                        || Objects.toString(row.name(), "").toLowerCase(Locale.ROOT).contains(search.toLowerCase(Locale.ROOT)))
                .sorted(memberOrder(request.getOrderBy(), request.getOrder())).toList();
        var result = new AccountRetrievePageResponse();
        result.setCount(rows.size());
        result.setAccountList(page(rows, request.getPage(), request.getSize()).stream()
                .map(row -> RegularMembers.account(row, binding)).toList());
        return result;
    }

    private static Comparator<Payload> memberOrder(String field, String order) {
        Comparator<Payload> comparator = switch (Objects.toString(field, "")) {
            case "accountName" -> Comparator.comparing(row -> Objects.toString(row.name(), ""));
            case "status", "vaStatus" -> Comparator.comparing(row -> Objects.toString(row.status(), ""));
            case "createdDate" -> Comparator.comparing(row -> Objects.toString(row.submitted(), ""));
            case "billAmount" -> Comparator.comparing(Payload::amount, Comparator.nullsLast(Comparator.naturalOrder()));
            default -> Comparator.comparing(Payload::number);
        };
        return "desc".equalsIgnoreCase(order) ? comparator.reversed() : comparator;
    }

    private List<Payload> selected(RequestHeader header, CustomerCodeAccountDTO item, VABalanceRequest request) {
        return members.list(header, item.getCustomerCode(), item.getAccountList()).stream()
                .sorted(memberOrder(request.getOrderBy(), request.getOrder())).toList();
    }

    private void validate(VABalanceRequest request) {
        if (request.getCustomerCodeList() == null || request.getCustomerCodeList().isEmpty()
                || request.getCustomerCodeList().stream().anyMatch(item -> item == null || !hasText(item.getCustomerCode()))
                || request.getCustomerCodeList().stream().map(CustomerCodeAccountDTO::getCustomerCode)
                .distinct().count() != request.getCustomerCodeList().size()) {
            throw new BusinessException(PARAM_VALID_ERROR);
        }
    }

    public Pagination<VirtualAccountSummaryVO> summary(RequestHeader header, VABalanceRequest request) {
        validate(request);
        List<VirtualAccountSummaryVO> groups = new ArrayList<>();
        int total = 0;
        int pages = 0;
        for (var item : request.getCustomerCodeList()) {
            var binding = authorized(header, item.getCustomerCode());
            var rows = selected(header, item, request);
            var slice = page(rows, request.getPage(), request.getSize());
            total += rows.size();
            pages = Math.max(pages, (int) Math.ceil((double) rows.size() / request.getSize()));
            var items = slice.stream().map(row -> VirtualAccountSummaryVO.VAAccount.builder()
                    .accountNo(row.number()).accountName(row.name()).createdDate(row.submitted())
                    .status(RegularMembers.status(row)).vaStatus(VirtualAccountStatusEnum.getDescriptionByCode(RegularMembers.status(row)))
                    .debtorStatus(row.status()).masterAccountNo(binding.masterAccount())
                    .billAmount(row.amount()).billDescription(row.description()).currency(row.currency())
                    .balanceList(List.of()).build()).toList();
            groups.add(new VirtualAccountSummaryVO(binding.company(), items, true, null));
        }
        Pagination<VirtualAccountSummaryVO> result = new Pagination<>();
        result.setLists(groups);
        result.setPageIndex(request.getPage());
        result.setPageSize(request.getSize());
        result.setTotalPage(pages);
        result.setTotalRecord(total);
        return result;
    }

    public VATransactionDownloadVO memberCsv(RequestHeader header, VABalanceRequest request) {
        validate(request);
        var csv = new StringBuilder("Company,VA Number,Name,Bill Amount,Currency,Description,Debtor Status,Submitted\r\n");
        for (var item : request.getCustomerCodeList()) {
            authorized(header, item.getCustomerCode());
            for (Payload row : selected(header, item, request)) {
                append(csv, row.company(), row.number(), row.name(), row.amount(), row.currency(),
                        row.description(), row.status(), row.submitted());
            }
        }
        return VATransactionDownloadVO.builder().download(csv.toString()).build();
    }

    static LocalDate date(String value) {
        try {
            if (value != null && value.length() == 10) {
                return LocalDate.parse(value);
            }
            if (value != null && value.length() == 19) {
                return LocalDateTime.parse(value.replace(' ', 'T')).toLocalDate();
            }
        } catch (DateTimeException ignored) {
            // Reject malformed values instead of sending an unbounded report request.
        }
        throw new BusinessException(PARAM_VALID_ERROR);
    }

    private List<Payment> payments(RequestHeader header, TransFilterDto filter, List<String> numbers) {
        String company = filter.getCustomerCode();
        LocalDate start = date(filter.getStartDate());
        LocalDate end = date(filter.getEndDate());
        return payments(header, company, start, end, numbers);
    }

    List<Payment> payments(RequestHeader header, String company, LocalDate start, LocalDate end, List<String> numbers) {
        if (end.isBefore(start)) {
            throw new BusinessException(PARAM_VALID_ERROR);
        }
        Set<String> selected = numbers == null ? Set.of() : new HashSet<>(numbers);
        Map<String, Object> fields = new HashMap<>();
        fields.put("value_date_from", start.toString());
        fields.put("value_date_to", end.toString());
        // This provider uses camel case only for the report's VA number.
        if (selected.size() == 1) {
            fields.put("virtualAccountNo", selected.iterator().next());
        }
        Payload data = api.call(header, RegularApi.Operation.REPORT, company, fields, null);
        if (data == null) {
            return List.of();
        }
        if (data.details() == null || data.details().stream().anyMatch(row -> row == null
                || !RegularSettings.reportCode(company).equals(RegularSettings.reportCode(row.company())) || !hasText(row.number()))) {
            throw new BusinessException(VA_TRANSACTIONS_LIST_ERROR);
        }
        return data.details().stream().filter(row -> selected.isEmpty() || selected.contains(row.number())).toList();
    }

    TransSummaryPageResponse transactions(RequestHeader header, TransSummaryPageRequest request) {
        var rows = payments(header, request.getFilter(), request.getAccountNoList());
        Comparator<Payment> order = switch (Objects.toString(request.getOrderBy(), "")) {
            case "ovaNo", "rvaNo", "virtualAccountNo" -> Comparator.comparing(Payment::number);
            case "originalAmount", "amount" -> Comparator.comparing(Payment::amount, Comparator.nullsLast(Comparator.naturalOrder()));
            case "virtualAccountName" -> Comparator.comparing(row -> Objects.toString(row.name(), ""));
            default -> Comparator.comparing(row -> Objects.toString(row.date(), ""));
        };
        var sorted = rows.stream().sorted("asc".equalsIgnoreCase(request.getOrder()) ? order : order.reversed()).toList();
        var result = new TransSummaryPageResponse();
        result.setCount(rows.size());
        result.setTransList(page(sorted, request.getPage(), request.getSize()).stream().map(row -> {
            var dto = new TransSummaryPageResponse.TransactionDto();
            dto.setOvaNo(row.number());
            dto.setVirtualAccountName(row.name());
            dto.setRaNo(row.account());
            dto.setOriginalAmount(row.amount());
            dto.setReferenceId(row.reference());
            dto.setPostingDateTime(row.date());
            dto.setPaymentType(row.type());
            dto.setPaymentDetails(java.util.stream.Stream.of(row.remark1(), row.remark2(), row.remark3())
                    .filter(org.springframework.util.StringUtils::hasText).collect(Collectors.joining(" ")));
            return dto;
        }).toList());
        return result;
    }

    TransactionDownloadResponse transactionCsv(RequestHeader header, TransDownloadRequest request) {
        var csv = new StringBuilder("Company,VA Number,Name,Account,Date,Reference,Type,Amount,Remark 1,Remark 2,Remark 3\r\n");
        for (Payment row : payments(header, request.getFilter(), request.getAccountNoList())) {
            append(csv, request.getFilter().getCustomerCode(), row.number(), row.name(), row.account(), row.date(), row.reference(),
                    row.type(), row.amount(), row.remark1(), row.remark2(), row.remark3());
        }
        return new TransactionDownloadResponse(csv.toString());
    }

    static <T> List<T> page(List<T> rows, Integer index, Integer size) {
        if (index == null || index < 0 || size == null || size < 1) {
            throw new BusinessException(PARAM_VALID_ERROR);
        }
        return rows.stream().skip((long) index * size).limit(size).toList();
    }

    static void append(StringBuilder csv, Object... values) {
        StringJoiner line = new StringJoiner(",");
        for (Object value : values) {
            String cell = Objects.toString(value, "");
            if (value instanceof String && (cell.stripLeading().matches("(?s)[=+@-].*") || cell.matches("(?s)[\\t\\r\\n].*"))) {
                cell = "'" + cell;
            }
            line.add("\"" + cell.replace("\"", "\"\"") + "\"");
        }
        csv.append(line).append("\r\n");
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/integration/regular/RegularSettings.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import lombok.Data;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

import java.net.URI;
import java.util.List;
import java.util.UUID;

import static com.ocbc.ms.va.detail.enums.ErrorCodeEnum.NO_ACCESS_MVA_ERROR;
import static org.springframework.util.StringUtils.hasText;

@Data
@Component
@ConfigurationProperties("va.regular")
public class RegularSettings {
    // Service name and port from the api-subs SIT/UAT charts. Override across namespaces.
    private String baseUrl = "http://api-subs-virtualaccount:8080";
    private String successCode;
    private String notFoundCode;
    private List<Binding> bindings = List.of();

    // api-subs has no contract discovery endpoint. Never accept these associations from a request.
    public record Binding(String orgId, String cif, String company, String masterAccount, UUID contractNo,
                          String companyName, String customerType) {
        public String label() {
            return hasText(companyName) ? company + " - " + companyName.strip() : company;
        }
    }

    private void validate() {
        boolean valid;
        try {
            URI uri = URI.create(baseUrl);
            valid = ("https".equalsIgnoreCase(uri.getScheme()) || "http".equalsIgnoreCase(uri.getScheme()))
                    && uri.getHost() != null && uri.getUserInfo() == null && uri.getQuery() == null
                    && uri.getFragment() == null && uri.getPort() != 0 && uri.getPort() <= 65535;
        } catch (IllegalArgumentException | NullPointerException ignored) {
            valid = false;
        }
        if (!valid || !hasText(successCode) || !hasText(notFoundCode) || successCode.equals(notFoundCode)
                || bindings == null || bindings.isEmpty()
                || bindings.stream().anyMatch(b -> b == null || !hasText(b.orgId()) || !hasText(b.cif())
                || !hasText(b.company()) || !hasText(b.masterAccount()) || b.contractNo() == null)
                || bindings.stream().map(Binding::contractNo).distinct().count() != bindings.size()) {
            throw new BusinessException("VADC-REG-CONFIG", "VA Regular provider or account mappings unavailable");
        }
    }

    List<Binding> visible(RequestHeader header) {
        if (!"ID".equals(header.getSourceCountry()) || !hasText(header.getOrgId()) || !hasText(header.getCifNo())) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        validate();
        var scoped = bindings.stream().filter(b -> b.orgId().equals(header.getOrgId()) && b.cif().equals(header.getCifNo())).toList();
        // The transaction history database represents company codes as integers.
        if (scoped.stream().map(b -> reportCode(b.company())).distinct().count() != scoped.size()) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        return scoped;
    }

    static String reportCode(String company) {
        return company != null && company.matches("[0-9]+") ? company.replaceFirst("^0+(?!$)", "") : company;
    }

    Binding company(RequestHeader header, String company) {
        var matches = visible(header).stream().filter(b -> b.company().equals(company)).toList();
        if (matches.size() != 1) {
            throw new BusinessException(NO_ACCESS_MVA_ERROR);
        }
        return matches.getFirst();
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/main/java/com/ocbc/ms/va/detail/service/workflow/pre/BatchCreateVirtualAccountService.java`

````java
package com.ocbc.ms.va.detail.service.workflow.pre;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.lib.its.model.dto.TransactionRecordGroupDTO;
import com.ocbc.ms.va.detail.config.VAMSConfig;
import com.ocbc.ms.va.detail.constant.Constant;
import com.ocbc.ms.va.detail.converter.VirtualAccountConverter;
import com.ocbc.ms.va.detail.enums.BatchStatusEnum;
import com.ocbc.ms.va.detail.enums.CountryEnum;
import com.ocbc.ms.va.detail.enums.ErrorCodeEnum;
import com.ocbc.ms.va.detail.enums.TransactionTaskTypeEnum;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.form.VirtualAccountBatchCreateForm;
import com.ocbc.ms.va.detail.form.VirtualAccountDto;
import com.ocbc.ms.va.detail.model.dto.VirtualAccountBatchCreateTransactionDTO;
import com.ocbc.ms.va.detail.model.response.AccountInquireResponse;
import com.ocbc.ms.va.detail.model.response.ContractInquiryResponse;
import com.ocbc.ms.va.detail.model.response.VAError;
import com.ocbc.ms.va.detail.service.helper.ErrorHelper;
import com.ocbc.ms.va.detail.service.helper.TransactionBatchCommandHelper;
import com.ocbc.ms.va.detail.service.helper.VAMSHelper;
import com.ocbc.ms.va.detail.util.CollectionUtil;
import com.ocbc.ms.va.detail.util.MapUtil;
import com.ocbc.ms.va.detail.util.StringUtil;
import com.ocbc.ms.va.detail.vo.VirtualAccountBatchCreateVO;
import com.ocbc.ms.va.detail.config.ManageConfig;
import com.ocbc.ms.va.detail.config.TacConfig;
import com.ocbc.ms.va.detail.converter.TransactionConverter;
import com.ocbc.ms.va.detail.service.AuditLogService;
import com.ocbc.ms.va.detail.service.TacAuthorizationService;
import com.ocbc.ms.va.detail.service.helper.CustomerEntitlementHelper;
import com.ocbc.ms.va.detail.service.helper.CustomerWorkflowHelper;
import com.ocbc.ms.va.detail.service.helper.TacAuthorizationHelper;
import com.ocbc.ms.va.detail.service.helper.TaskListHelper;
import com.ocbc.ms.va.detail.service.helper.TransactionCommandHelper;
import com.ocbc.ms.va.detail.service.helper.TransactionHelper;
import com.ocbc.ms.va.detail.service.workflow.post.PostAuthorizeServiceManage;
import lombok.extern.slf4j.Slf4j;
import org.apache.commons.lang3.StringUtils;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.function.Predicate;
import java.util.stream.Collectors;

@Service
@Slf4j
public class BatchCreateVirtualAccountService extends AbstractWorkflowService<VirtualAccountBatchCreateForm, VirtualAccountBatchCreateVO, VirtualAccountBatchCreateTransactionDTO> {

    private final VAMSHelper vamsHelper;
    private final VAMSConfig vamsConfig;
    private final TransactionBatchCommandHelper transactionBatchCommandHelper;
    private final VirtualAccountConverter virtualAccountConverter;

    public BatchCreateVirtualAccountService(TransactionCommandHelper transactionCommandHelper,
                                            TransactionConverter transactionConverter,
                                            TaskListHelper taskListHelper,
                                            CustomerWorkflowHelper customerWorkflowHelper,
                                            CustomerEntitlementHelper customerEntitlementHelper,
                                            TransactionHelper transactionHelper,
                                            TacConfig tacConfig,
                                            ManageConfig manageConfig,
                                            PostAuthorizeServiceManage postAuthorizeServiceManage,
                                            AuditLogService auditLogService,
                                            TacAuthorizationService tacAuthorizationService,
                                            TacAuthorizationHelper tacAuthorizationHelper,
                                            VAMSHelper vamsHelper,
                                            VAMSConfig vamsConfig,
                                            TransactionBatchCommandHelper transactionBatchCommandHelper,
                                            VirtualAccountConverter virtualAccountConverter) {
        super(transactionCommandHelper, transactionConverter, taskListHelper, customerWorkflowHelper,
                customerEntitlementHelper, transactionHelper, tacConfig, manageConfig,
                postAuthorizeServiceManage, auditLogService, tacAuthorizationService, tacAuthorizationHelper);
        this.vamsHelper = vamsHelper;
        this.vamsConfig = vamsConfig;
        this.transactionBatchCommandHelper = transactionBatchCommandHelper;
        this.virtualAccountConverter = virtualAccountConverter;
    }
    private Predicate<String> isHkCountry = (String countryCode) -> CountryEnum.HK.getCode().equalsIgnoreCase(countryCode);

    @Override
    protected void checkReqParam(RequestHeader requestHeader, VirtualAccountBatchCreateForm virtualAccountBatchCreateForm) {
        log.info("check batch crate va parameter");
        ContractInquiryResponse.Contract contract = vamsHelper.getContract(requestHeader, requestHeader.getCifNo(), virtualAccountBatchCreateForm.getCustomerCode(), null);
        try {
            if (CountryEnum.isID(requestHeader.getSourceCountry())) {
                var rows = virtualAccountBatchCreateForm.getVirtualAccountDtoList();
                if (virtualAccountBatchCreateForm.getUploadId() == null || CollectionUtil.isEmpty(rows)
                        || rows.size() > vamsConfig.getBatchCreateSize()) {
                    throw new BusinessException(ErrorCodeEnum.PARAM_VALID_ERROR);
                }
                // ID uses a debtor code separate from the company. checkParam validates the saved rows.
            } else {
                validParam(requestHeader, virtualAccountBatchCreateForm, contract);
            }
            transactionHelper.checkParam(requestHeader, virtualAccountBatchCreateForm, contract, ErrorCodeEnum.NO_ACCESS_BATCH_CREATE_VA_ERROR);
        } catch(Exception e) {
            String fileName = virtualAccountBatchCreateForm.getFileName();
            if (StringUtil.isNotBlank(fileName)) {
                transactionBatchCommandHelper.saveTransactionBatchRecord(requestHeader, null,
                        supportTransactionTaskType().name(), BatchStatusEnum.UPLOAD_FAILED, fileName, ErrorHelper.getVAError(e));
            }
            throw e;
        }
        virtualAccountBatchCreateForm.setVirtualAccountNoList(virtualAccountConverter.convertToVANoList(virtualAccountBatchCreateForm.getVirtualAccountDtoList()));
    }

    @Override
    protected void afterTacPass(RequestHeader requestHeader, TransactionRecordGroupDTO transactionRecordGroupDTO, VirtualAccountBatchCreateForm virtualAccountBatchCreateForm) {
        if (CountryEnum.isID(requestHeader.getSourceCountry())) {
            // The upload already has its own audit and status before authorization.
            return;
        }
        String fileName = virtualAccountBatchCreateForm.getFileName();
        if (StringUtil.isNotBlank(fileName)) {
            transactionBatchCommandHelper.saveTransactionBatchRecord(requestHeader, transactionRecordGroupDTO.getTransactionRecordGroupId(),
                    supportTransactionTaskType().name(), BatchStatusEnum.UPLOADED_SUCCESSFULLY, fileName, null);
        }
    }

    /**
     * valid param for virtual account format
     * @param requestHeader
     * @param virtualAccountBatchCreateForm
     * @param contract
     */
    private void validParam(RequestHeader requestHeader, VirtualAccountBatchCreateForm virtualAccountBatchCreateForm, ContractInquiryResponse.Contract contract) {
        Map<String, List<VAError>> vaErrorMap = new HashMap<>();
        List<VirtualAccountDto> virtualAccountDtoList = virtualAccountBatchCreateForm.getVirtualAccountDtoList();
        if (CollectionUtil.isEmpty(virtualAccountDtoList)) {
            throw new BusinessException(ErrorCodeEnum.PARAM_MISSING_ERROR);
        }
        virtualAccountDtoList = virtualAccountDtoList.stream().filter(dto -> StringUtil.isNotBlank(dto.getAccountNo())
                || StringUtil.isNotBlank(dto.getAccountName()) || StringUtil.isNotBlank(dto.getRefNo())).collect(Collectors.toList());
        if (virtualAccountDtoList.isEmpty()) {
            throw new BusinessException(ErrorCodeEnum.PARAM_MISSING_ERROR);
        }
        if (virtualAccountDtoList.size() > vamsConfig.getBatchCreateSize()) {
            vaErrorMap.put("0", Arrays.asList(VAError.buildVAError(ErrorCodeEnum.BATCH_CREATE_SIZE_EXCEED_ERROR.getCode(),
                    StringUtil.replace(ErrorCodeEnum.BATCH_CREATE_SIZE_EXCEED_ERROR.getMsg(), "{}", String.valueOf(vamsConfig.getBatchCreateSize())))));
            throw new BusinessException(ErrorCodeEnum.PARAM_VALID_ERROR, vaErrorMap);
        }
        virtualAccountBatchCreateForm.setVirtualAccountDtoList(virtualAccountDtoList);
        for (int i = 0, size = virtualAccountDtoList.size(); i < size; i++) {
            VirtualAccountDto virtualAccountDto = virtualAccountDtoList.get(i);
            List<VAError> vaErrorList = new ArrayList<>();
            try {
                vamsHelper.checkAccountNoCSV(virtualAccountDto.getAccountNo());
                virtualAccountDto.setAccountNo(vamsHelper.removeAccountNoCSVSplit(virtualAccountDto.getAccountNo()));
                if (isHkCountry.test(requestHeader.getSourceCountry())) {
                    //check whether account is under same customer code
                    checkVAAccountAlignWithCustomerCode(virtualAccountBatchCreateForm.getCustomerCode(), virtualAccountDto.getAccountNo());
                }
            } catch(BusinessException be) {
                vaErrorList.add(VAError.buildVAError(be.getCode(), be.getMessage()));
            }
            try {
                if (isHkCountry.test(requestHeader.getSourceCountry())) {
                    //check whether all VA account numbers are zero
                    vamsHelper.checkNonZeroVAAccountNumber(virtualAccountDto.getAccountNo());
                }
            } catch(BusinessException be) {
                vaErrorList.add(VAError.buildVAError(be.getCode(), be.getMessage()));
            }
            try {
                if (isHkCountry.test(requestHeader.getSourceCountry())) {
                    //check whether account exists
                    checkVAAccountNoExists(requestHeader, virtualAccountDto.getAccountNo());
                }
            } catch(BusinessException be) {
                vaErrorList.add(VAError.buildVAError(be.getCode(), be.getMessage()));
            }
            try {
                String accountName = StringUtil.upper(virtualAccountDto.getAccountName());
                virtualAccountDto.setAccountName(accountName);
                vamsHelper.checkAccountName(requestHeader, accountName);
            } catch(BusinessException be) {
                vaErrorList.add(VAError.buildVAError(be.getCode(), be.getMessage()));
            }
            try {
                String refNo = StringUtil.upper(virtualAccountDto.getRefNo());
                virtualAccountDto.setRefNo(refNo);
                vamsHelper.checkRefNo(requestHeader, contract, refNo);
            } catch(BusinessException be) {
                vaErrorList.add(VAError.buildVAError(be.getCode(), be.getMessage()));
            }
            if (CollectionUtil.isNotEmpty(vaErrorList)) {
                vaErrorMap.put(String.valueOf(i), vaErrorList);
            }
        }
        if (MapUtil.isNotEmpty(vaErrorMap)) {
            throw new BusinessException(ErrorCodeEnum.PARAM_VALID_ERROR, vaErrorMap);
        }
    }

    @Override
    public TransactionTaskTypeEnum supportTransactionTaskType() {
        return TransactionTaskTypeEnum.VA_BATCH_CREATE;
    }

    private void checkVAAccountNoExists(RequestHeader requestHeader, String accountNo) {
        AccountInquireResponse accountInquireResponse = vamsHelper.getVirtualAccount(requestHeader, accountNo);
        if (accountInquireResponse != null && accountInquireResponse.getAccount() != null) {
            throw new BusinessException(ErrorCodeEnum.VA_ACCOUNTS_EXISTS_ERROR);
        }
    }

    private void checkVAAccountAlignWithCustomerCode(String customerCode, String accountNo) {
        if (!accountNo.replaceAll(Constant.DASH, StringUtils.EMPTY).startsWith(customerCode)) {
            throw new BusinessException(ErrorCodeEnum.HK_VA_ACCOUNT_MISMATCH_ERROR);
        }
    }

}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-core/src/test/java/com/ocbc/ms/va/detail/integration/regular/RegularReportDataTest.java`

````java
package com.ocbc.ms.va.detail.integration.regular;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.va.detail.exceptions.BusinessException;
import com.ocbc.ms.va.detail.exceptions.UnconfirmedVAOperationException;
import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Filter;
import com.ocbc.ms.va.detail.integration.regular.RegularReportData.Member;
import com.ocbc.ms.va.detail.service.helper.AccountHelper;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.*;

import static com.ocbc.ms.va.detail.enums.TransactionTaskTypeEnum.VA_BATCH_CREATE;
import static com.ocbc.ms.va.detail.integration.regular.RegularApi.Operation.*;
import static java.nio.charset.StandardCharsets.UTF_8;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class RegularReportDataTest {
    private final RequestHeader header = mock(RequestHeader.class);
    private final RegularApi api = mock(RegularApi.class);
    private final RegularSettings settings = mock(RegularSettings.class);
    private final AccountHelper accounts = mock(AccountHelper.class);
    private final MemberConfirmations confirmations = mock(MemberConfirmations.class);
    private final RegularMembers members = new RegularMembers(api, settings, accounts, confirmations);
    private final RegularReports reports = new RegularReports(settings, members, accounts, api);
    private final RegularReportData data = new RegularReportData(settings, accounts, reports, members, confirmations);
    private final RegularSettings.Binding binding = new RegularSettings.Binding("ORG", "CIF", "8888", "master",
            UUID.randomUUID(), "Example", "NON AUTO DEBIT");

    @Test
    void postingKeepsDebtorCodeAndOnlyAcknowledgesMatchingResponses() {
        when(settings.company(header, "8888")).thenReturn(binding);
        when(accounts.matchMasterAccountNo(eq(header), anyList())).thenReturn("master");
        var rows = MemberFile.parse("list.txt", "001234567890|Example|10|July|A".getBytes(UTF_8), 1);
        var response = new RegularApi.Payload("ORG", "checker", "8888", "001234567890", "Example",
                BigDecimal.TEN, "July", "A", "2026-07-02 10:15:00", "IDR", null, null, null, null);
        when(api.call(eq(header), eq(WRITE), eq("8888"), anyMap(), eq("ref"))).thenReturn(response);
        members.execute(header, "8888", binding.contractNo(), "master", "ref", VA_BATCH_CREATE, rows);
        verify(confirmations).save(binding, response, rows.getFirst());
        when(api.call(eq(header), eq(WRITE), eq("8888"), anyMap(), eq("next"))).thenReturn(null);
        assertThrows(UnconfirmedVAOperationException.class, () ->
                members.execute(header, "8888", binding.contractNo(), "master", "next", VA_BATCH_CREATE, rows));
        verifyNoMoreInteractions(confirmations);
    }

    @Test
    void summaryRequiresMasterAccessEvenWhenCompanyMatches() {
        when(settings.company(header, "8888")).thenReturn(binding);
        assertThrows(BusinessException.class, () -> data.summary(header, new Filter("8888", null, null)));
        verifyNoInteractions(api, confirmations);
    }

    @Test
    void summaryReconcilesConfirmedRowsUntilReplicationCatchesUp() {
        var member = new Member(binding.label(), "001234567890", "Example", "July", BigDecimal.TEN,
                "2026-07-02 10:15:00", binding.customerType());
        var pending = new MemberConfirmations.Change(UUID.randomUUID(), false, member);
        var snapshot = new LinkedHashMap<String, Member>();
        assertFalse(MemberConfirmations.apply(snapshot, pending));
        assertEquals(member, snapshot.get(member.memberCode()));
        assertTrue(MemberConfirmations.apply(snapshot, pending));
        assertEquals(1, snapshot.size());
        var deletion = new MemberConfirmations.Change(UUID.randomUUID(), true, member);
        assertFalse(MemberConfirmations.apply(snapshot, deletion));
        assertTrue(snapshot.isEmpty());
        assertTrue(MemberConfirmations.apply(snapshot, deletion));
    }

    @Test
    void historyUsesCompanyAndRangeAndRejectsForeignRows() {
        when(settings.company(header, "8888")).thenReturn(binding);
        when(accounts.matchMasterAccountNo(eq(header), anyList())).thenReturn("master");
        var today = LocalDate.now(java.time.ZoneId.of("Asia/Jakarta")).toString();
        var payment = new RegularApi.Payment("8888", "8888001234567890", "Example", "debtor", "ref",
                today, "IDR", BigDecimal.TEN, null, null, null, null, null, null);
        var response = new RegularApi.Payload("ORG", "user", null, null, null, null, null, null, null,
                null, null, null, null, List.of(payment));
        when(api.call(header, REPORT, "8888", Map.of("value_date_from", today, "value_date_to", today), null))
                .thenReturn(response);
        var row = data.history(header, new Filter("8888", today, today)).getFirst();
        assertEquals("VA8888001234567890", row.vaNumber());
        assertNull(row.transactionType());
        assertThrows(BusinessException.class, () -> RegularReportData.transaction("1111", payment));
    }

    @Test
    void inclusiveNinetyDaysAndJakartaRetention() {
        LocalDate t = LocalDate.of(2027, 1, 2);
        var defaults = RegularReportData.range(new Filter("8888", null, null), t);
        assertEquals(t.minusDays(7), defaults.from());
        assertEquals(t, defaults.to());
        assertDoesNotThrow(() -> RegularReportData.range(new Filter("8888", t.minusDays(89).toString(), null), t));
        for (var bad : List.of(new Filter("8888", t.minusDays(90).toString(), null),
                new Filter("8888", "2026-01-01", "2026-01-02"), new Filter("8888", "2027-01-02", "2027-01-01"),
                new Filter("8888", null, "2027-01-03"))) {
            assertThrows(BusinessException.class, () -> RegularReportData.range(bad, t));
        }
    }
}
````

### `ms-virtual-account-corp/ms-virtual-account-detail-corp-svc/src/main/java/com/ocbc/ms/va/detail/controller/RegularReportController.java`

````java
package com.ocbc.ms.va.detail.controller;

import com.ocbc.ms.core.bean.RequestHeader;
import com.ocbc.ms.cust.entitlement.sdk.annotation.ValidatedCustEntitlementAction;
import com.ocbc.ms.va.detail.annotation.RequestHeaders;
import com.ocbc.ms.va.detail.config.VAEntitlementActivateProxy;
import com.ocbc.ms.va.detail.integration.regular.RegularReportData;
import com.ocbc.ms.va.detail.integration.regular.RegularReportData.*;
import com.ocbc.ms.va.detail.vo.ResponseVO;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

import static com.ocbc.ms.va.detail.constant.Constant.MANAGE_VIRTUAL_ACCOUNT;

@RestController
@RequiredArgsConstructor
@RequestMapping("/v1/mva/report")
@ConditionalOnProperty(name = "ms.country", havingValue = "ID")
public class RegularReportController {
    private final RegularReportData reports;

    @RequestHeaders
    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
            customerActiveProxy = VAEntitlementActivateProxy.class)
    @PostMapping("/company-code/list")
    public ResponseEntity<ResponseVO<List<Company>>> companies(
            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header) {
        return ResponseEntity.ok(new ResponseVO<>(reports.companies(header)));
    }

    @RequestHeaders
    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
            customerActiveProxy = VAEntitlementActivateProxy.class)
    @PostMapping("/regular/transaction-history")
    public ResponseEntity<ResponseVO<List<Transaction>>> history(
            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header,
            @RequestBody Filter filter) {
        return ResponseEntity.ok(new ResponseVO<>(reports.history(header, filter)));
    }

    @RequestHeaders
    @ValidatedCustEntitlementAction(productCode = MANAGE_VIRTUAL_ACCOUNT, actionCode = "VIEW",
            customerActiveProxy = VAEntitlementActivateProxy.class)
    @PostMapping("/regular/member-summary")
    public ResponseEntity<ResponseVO<List<Member>>> summary(
            @RequestAttribute(RequestHeader.HEADERS) RequestHeader header,
            @RequestBody Filter filter) {
        return ResponseEntity.ok(new ResponseVO<>(reports.summary(header, filter)));
    }
}
````

