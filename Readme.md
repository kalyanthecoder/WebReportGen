# MISIC Psychological Reporting System 🧠

An automated clinical tool built for psychologists to streamline patient assessments, score IQ tests based on standard norms, and generate professional medical reports.

## 🚀 Hackathon Progress (Phase 1 & 2)

I have successfully implemented the following core requirements:

### 1. Enhanced Data Entry (Informant & School)
- **Informant Selection:** Added "Parents" and "Other" options.
- **Conditional UI:** Integrated dynamic text fields that appear only when "Other" is selected for either the Informant or the School details.

### 2. Clinical Categorization & Logic
- **Terminology Updates:** Updated test findings to align with modern clinical standards:
  - "Low performance" → **Low level of intelligence**
  - "Average of performance" → **Average level of intelligence**
  - Added **Borderline level of intellectual functioning**.
- **Social Savvy Relocation:** Moved "Social Savvy" out of the Educational Assessment section to ensure accurate categorization.

### 3. Intelligence Scoring Engine (Requirement #6)
- **Raw Score Privacy:** Removed Verbal, Performance, and Overall Raw Scores from the final report display to focus on standardized results.
- **PQ & IQ Focus:** The system now prioritizes Performance Quotient (PQ) and Total IQ.
- **Ceiling Score Logic:** Implemented a failsafe where raw scores exceeding the norm table are automatically assigned the highest possible TQ score instead of returning "N/A".

### 4. Educational Assessment & Math Logic
- **NIMHANS Math Assessment:** Changed from automatic display to a dynamic presentation method.
- **Correction Logic:** Refined the input fields for Learning Age and Reading Age.

---

## 🛠️ Tech Stack

**Frontend:** React.js, Vite, Tailwind CSS, React Hook Form
**Backend:** Node.js, Express, MongoDB
**Reporting:** Puppeteer (PDF Generation), Docxtemplater (Bonus DOCX exploration)

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kalyanthecoder/WebReportGen.git

**1.Install Dependencies**
# For Frontend
cd frontend && npm install

# For Backend
cd backend && npm install

**3.Environment Variables:**
MONGO_URI=your_mongodb_connection_string
PORT=8000

**4.Run the Application:**
# Terminal 1 (Frontend)
npm run dev

# Terminal 2 (Backend)
node index.js

***5.Ongoing Requirements
[ ] Finalize "Type-and-Suggest" system for Presenting Complaints.
[ ] Implement Summary Dropdown selection.
[ ] Complete DOCX export functionality.***