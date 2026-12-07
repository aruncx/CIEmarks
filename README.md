# KTU CIE Marks Analyzer

**Intelligent Internal Assessment & Marks Distribution** for faculty of colleges affiliated to APJ Abdul Kalam Technological University (KTU), Kerala.

Designed & developed by **Arun Xavier**, Dept. of EEE, Vidya Academy of Science and Technology, Thrissur.

## What it does

1. **Choose the scheme**: KTU 2024 (40 marks: Attendance 5, Assignments 7.5 + 7.5, Series Tests 10 + 10) or KTU 2019 (50 marks: Attendance 10, Assignment/Quiz/Course project 15, Continuous Assessment Tests 12.5 + 12.5). Then **upload the KTU PDF**: the *Student Examination Eligibility Report* from the KTU portal. Student names, register numbers, attendance %, internal marks and course details are read automatically, across all pages.
2. **Papers & Marks**: upload the Series Test 1 and Series Test 2 question papers (PDF or Word .docx). Questions, marks, sub-questions, Part A / Part B and OR choices are detected, and you confirm the pattern. Then paste the marks straight from Excel: Register No. | Name | Series 1 | Series 2 | Assignment 1 | Assignment 2. For KTU 2024 **PBL courses** (course code starting with `PB`, detected automatically) a single **Project (30)** column replaces the two assignments, giving Attendance 5 + Project 30 + Series 12.5 + 12.5 = 60.
3. **Configure**: the chosen scheme's split is filled in automatically and can be adjusted; 20 and 60-mark (PBL) courses can be configured under the 2024 scheme. You also choose how absentees and mismatched marks are handled.
4. **Match students**: by register number, then by name. Spelling differences are offered for confirmation.
5. **Review, edit & verify**: an editable student-wise table with search, filters, sorting and summary charts.
6. **Question-wise split-up**: each student's Series 1 and Series 2 marks are split across the questions. OR choices share one column, and questions without marks are left blank.
7. **Download**: one Excel workbook (Print Format, Series 1 & 2 split-ups, Final Marks, Summary, Configuration, Notes) and one PDF report. The printable sheets and the PDF carry only the marks and signature lines; how each mark was worked out is listed on the Notes sheet.

Absent marks can be entered as `AB`, `-1`, `.1` or left blank.

## Privacy

Everything runs in the browser. PDFs, question papers and marks are **never uploaded to any server**. Saved analyses stay in the browser's local storage on that computer only.

## Hosting on GitHub Pages

The whole app is a single static file: `index.html`.

1. Create a new **public** repository on GitHub (for example `ktu-cie-marks-analyzer`).
2. Upload `index.html`, `README.md` and `.nojekyll` to the repository root (**Add file → Upload files**, then **Commit changes**).
   - `.nojekyll` is an empty file. If your file browser hides it, you can skip it; the site still works.
3. Open **Settings → Pages**. Under **Build and deployment**, set *Source* to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/ktu-cie-marks-analyzer/`.

To update the site later, upload the new `index.html` over the old one and commit.

## Requirements

- A modern browser (Chrome, Edge or Firefox; Safari also works).
- An internet connection when the page loads. The PDF reader, Word reader, Excel and PDF libraries load from the jsDelivr CDN:
  `pdfjs-dist 3.11.174`, `mammoth 1.8.0`, `exceljs 4.4.0`, `jspdf 2.5.1`, `jspdf-autotable 3.8.2` and (only for scanned PDFs) `tesseract.js 5.1.1`.
- Old Word 97–2003 (`.doc`) question papers are not supported. Save them as `.docx` or PDF first.

## Note

Assignment marks are derived from the KTU internal mark and are shown as provisional until the faculty member verifies them. The question-wise split-up is generated from each student's Series total. Every row whose Series mark was worked out from the KTU mark is listed in the remarks of the Excel and PDF outputs. The faculty member remains responsible for checking all records before submission.
