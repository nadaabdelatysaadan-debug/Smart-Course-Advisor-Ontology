# Smart Course Advisor Ontology (CF321 - Project 2)

## 1. Problem Definition
University students often struggle to determine which courses they are eligible to enroll in based on completed prerequisites and academic standing (GPA), and academic advisors need an automated, consistent way to evaluate eligibility.
- **Intended Users:** Academic advisors and undergraduate students.
- **Competency Questions Answered:**
  1. Which students qualify for honors standing (`honors_student`) based on a GPA of 3.5 or higher (`student and (has_gpa some xsd:decimal[>= 3.5])`)?
  2. Which students are eligible for specific courses (such as AI or OOP) based on completed prerequisites (`has_completed`)?
  3. Are core concepts and course categories logically disjoint (`course` vs. `person`, `core_course` vs. `elective_course`)?

## 2. Ontology Modeling Overview
- **Main Hierarchies:** `course` (`core_course`, `elective_course`) and `person` (`student`, `eligible_for_ai`, `eligible_for_oop`, `honors_student`).
- **Key Axioms:** Disjointness constraints across major/course categories and defined class expressions (`Equivalent To`) for automated classification.
- **Properties:**
  - Object Property: `has_completed` linking students to courses.
  - Data Property: `has_gpa` (`xsd:decimal`) representing student GPA.
- **Individuals & Test Cases:** Includes positive and negative test individuals (`student_Nada`, `Student_Menna`, and `student_kareem` with GPA `2.4`) to verify inference and rejection behavior.

## 3. Reasoning, Queries, and Testing
- **Reasoner:** HermiT (synchronized in Protégé).
- **DL Queries & Inference:** Running the reasoner classifies eligible and honors students automatically under inferred views and `DL Query`.
- **Changed-Fact Test:** Updating a student's `has_gpa` value or `has_completed` assertion and re-synchronizing the reasoner dynamically updates inferred class memberships.

## 4. How to Run
1. Open `SmartCourseAdvisor.owl` in **Protégé**.
2. Go to **Reasoner > Synchronize reasoner**.
3. Inspect inferred individuals under **Individuals by class** or run expressions in **DL Query**.
4.
