# Student Attendance Management System (VDM++)

Formal specification of a **Student Attendance Management System** written in **VDM++** using **The VDM++ Toolbox Lite** for **TMA3093 Formal Methods (Semester 1, 2026/2027) — Assignment 2**, Group G14 (Lecturer: **Edwin ak Mit**), Universiti Malaysia Sarawak (UNIMAS)[cite: 2, 3, 4].

## Scope
The specification is confined to a single institution and covers:
- Student registration
- Attendance recording
- Attendance status tracking
- Attendance report generation

**Out of scope:** biometric integration, parent notifications, and multi-campus networking[cite: 4].

---

## Project Objectives
1. **Efficient Attendance Marking:** To develop a reliable system that allows lecturers or teachers to mark student attendance efficiently, reducing the time and effort required for manual attendance recording.
2. **Duplicate Prevention:** To prevent students from being marked more than once in the same class session by ensuring that each student has only one attendance record per session.
3. **Automated Reporting:** To automatically calculate student attendance percentages based on the total number of classes attended, allowing students with low attendance rates to be identified accurately.
4. **Organized & Consistent Tracking:** To provide an organized attendance tracking system that allows authorized users to retrieve, update, and review student attendance records while maintaining data accuracy and consistency[cite: 4].

> **Traceability:** Every `.vpp` file must include inline comments tagged with `-- [Objective X]: ...` demonstrating how types, invariants, preconditions, postconditions, and functions meet the objectives above.

---

## Team Members (Group G14) & File Distribution

| No. | Name | Matric No. | Assigned File | Responsibility | Objective Focus |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Mohammad Zulirfan Bin Norul | 105084 | `Types.vpp` | Shared types, enums (`Status`), constants, and integration | Architecture |
| 2 | Clarance Owen Anak Lin | 98534 | `StudentRegistry.vpp` | Student registration & uniqueness invariants | Objective 4 |
| 3 |  |  | `SessionSchedule.vpp` | Class session creation/closure & enrolled students | Objectives 1 & 4 |
| 4 | Muhammad Afiq Bin Sakub | 102719 | `AttendanceSystem.vpp` | `MarkAttendance` operation & duplicate-prevention precondition/map | Objectives 1 & 2 |
| 5 |  |  | `AccessControl.vpp` | Authorization checks for retrieving and updating records safely | Objective 4 |
| 6 | Muhammad Izzan Danish Bin Mohd Taufik | 102754 | `AttendanceReport.vpp` | Percentage calculation (including 0-session edge case) & low-attendance flagging | Objective 3 |
| 7 | Norhadeef Danish Eidraky bin Norhelmy | 97636 | `TestRunner.vpp` | Interpreter test runs, Log Window verification & final 10-minute video | Verification[cite: 3, 4] |

---

## Repository Structure

```text
student-attendance-vdmpp/
├── StudentAttendance.prj       # VDM++ Toolbox Lite project file (links all .vpp files)
├── Types.vpp                   # Shared types, enums, and constants
├── StudentRegistry.vpp         # Student registration & uniqueness invariants
├── SessionSchedule.vpp         # Class session management
├── AttendanceSystem.vpp        # Attendance recording & duplicate prevention
├── AccessControl.vpp           # Authorized retrieval & status updates
├── AttendanceReport.vpp        # Percentage calculation & low-attendance flagging
└── TestRunner.vpp              # Controlled test harness & execution traces
