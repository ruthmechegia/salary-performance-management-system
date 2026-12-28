# Salary & Performance Management System

A systems analysis and design project for Federated Insurance: replace a legacy, salary-only tool with one system for salary projections, performance reviews, approvals and budget tracking, used by every employee instead of one department.

- **Course:** CIS 380, Minnesota State University, Mankato (Fall 2024)
- **Team 3 (4 students):** Ruth Mechegia, Mckenzie Ebert, Pawan Oli, Hassan Hayle
- **My role:** Business Analyst. I focused on the annual performance review process: evaluating data, identifying risks and opportunities, and recommending improvements. I also designed the Quarterly Performance Review screens in the wireframe prototype and the employee view of performance reports.

![Manager dashboard wireframe](wireframes/1-dashboards/manager-dashboard.png)

## The problem
The client's old system was written in a 4GL language that is no longer supported, handled only salary (no performance reviews or promotions), and was used by a single department. Managers did salary math by hand, which made budgets inaccurate and error-prone.

**Goals:** accurate budgeting, higher efficiency, ease of use.

## What we delivered
| Phase | Deliverables |
|---|---|
| Planning | Project scope, work breakdown structure, feasibility analysis, SWOT analysis, risk management plan |
| Requirements | Stakeholder interviews and feedback from Federated employees, requirements list for salary, performance, approvals, notifications and access control |
| System design | Business process flows, functional decomposition diagram, data flow diagram, ERD, data dictionary, use cases |
| Prototype | 52-screen clickable wireframe prototype and a recorded demo |

## Key features designed
- **Salary increase projections** calculated from projected performance ratings and merit guidelines
- **Performance reviews:** staff rankings, rating groups with target percentages, and a required explanation when ratings differ from expectations
- **Approval workflow** from supervisors to managers to executives, with notifications
- **Budget tracking** for salary and promotion budgets
- **Role-based access** so employees only see their own data and managers see their team

<p>
  <img src="wireframes/2-performance-projections/assign-performance-ratings.png" alt="Assign performance ratings screen" width="48%">
  <img src="wireframes/2-performance-projections/projections-review-report.png" alt="Projections review report" width="48%">
</p>

### Quarterly performance review screens
<p>
  <img src="wireframes/4-quarterly-performance-review/manager-previous-report.png" alt="Manager view of an employee's quarterly performance report" width="48%">
  <img src="wireframes/4-quarterly-performance-review/employee-previous-report.png" alt="Employee view of their own quarterly performance report" width="48%">
</p>

*Left: what a manager sees. Right: what the employee sees.*

**Working prototype:** we also built part of the system in Microsoft Access. [Watch the demo](demo/access-prototype-demo.mp4). All names, salaries and ratings in it are dummy data.

See all the selected screens in the [wireframe gallery](wireframes/README.md).

## Repository contents
| Folder | What's inside |
|---|---|
| [`docs/project-planning/`](docs/project-planning) | Project scope, requirements list, work breakdown structure (PDF and Excel), feasibility analysis, SWOT analysis and risk management plan |
| [`docs/system-design/`](docs/system-design) | Business process flows, functional decomposition diagram, data flow diagram, ERD and data dictionary |
| [`docs/final-presentation.pdf`](docs/final-presentation.pdf) | Final presentation, given to Federated employees |
| [`demo/`](demo) | Screen recording of the working Microsoft Access prototype (about 4 minutes) |
| [`wireframes/`](wireframes) | Screens from the prototype, grouped by feature |

## Skills shown
Requirements gathering · stakeholder interviews · process modeling · data modeling · Microsoft Access · wireframing · project planning
