# Employee Management System with Task Kanban

## Goal Description
Build a Spring Boot + React full-stack application for enterprise employee management. The system provides employee registration/login via email, role-based access control with organization hierarchy, and a task Kanban board where managers can assign tasks to subordinates. The frontend and backend are served from a unified port with Swagger API documentation.

## Acceptance Criteria

- AC-1: User Registration and Authentication
  - Positive Tests (expected to PASS):
    - User can register with valid email address and receive verification code
    - User can login with registered email and correct password
    - User can reset password via email verification
    - JWT token is returned upon successful login
  - Negative Tests (expected to FAIL):
    - Registration fails with invalid email format
    - Login fails with incorrect password
    - Unauthorized access to protected endpoints returns 401
  - AC-1.1: Email Service Integration
    - Positive: Verification code sent to configured email address
    - Negative: Email service fails gracefully when misconfigured

- AC-2: Role-Based Access Control and Organization Hierarchy
  - Positive Tests (expected to PASS):
    - Users can be assigned roles (CEO, CTO, Manager, Developer, etc.)
    - Organization hierarchy is displayed with reporting relationships
    - Higher-level users can view all subordinate employees
    - Administrators can remove users from the system
  - Negative Tests (expected to FAIL):
    - Regular users cannot access admin-only functions
    - Users cannot view employees outside their reporting chain (unless admin)
    - Cannot assign task to user outside organizational hierarchy

- AC-3: Task Kanban Board
  - Positive Tests (expected to PASS):
    - Kanban board displays tasks in columns (To Do, In Progress, Done)
    - Manager can assign tasks to direct subordinates
    - Users can view their assigned tasks
    - Users can view tasks they have created
    - Task status can be updated by task owner
  - Negative Tests (expected to FAIL):
    - Cannot assign task to user without hierarchical relationship
    - Cannot modify tasks created by other users (except manager)
    - Cannot delete completed tasks without proper permission

- AC-4: Unified Port Deployment
  - Positive Tests (expected to PASS):
    - Both Spring Boot backend and React frontend accessible via single port
    - Swagger UI accessible at /swagger-ui.html
    - API endpoints return proper CORS headers for frontend
  - Negative Tests (expected to FAIL):
    - Frontend routes return 404 when accessed directly

- AC-5: Database Integration
  - Positive Tests (expected to PASS):
    - MySQL database stores all entities (users, roles, tasks)
    - Application starts with auto-create schema
    - Foreign key relationships enforced
  - Negative Tests (expected to FAIL):
    - Application fails to start without MySQL connection

- AC-6: README Documentation
  - Positive Tests (expected to PASS):
    - README.md exists at project root with project title and description
    - Prerequisites section lists required tools (Java, Node.js, MySQL)
    - Installation steps cover backend and frontend setup
    - Configuration options documented with examples
    - Project structure overview included
  - Negative Tests (expected to FAIL):
    - Missing required sections in README

## Path Boundaries

### Upper Bound (Maximum Acceptable Scope)
The implementation includes Spring Boot REST API with Spring Security + JWT authentication, React frontend with routing, MySQL database with JPA/Hibernate, unified port deployment via Spring Boot serving static React files, email service integration with configurable SMTP, role-based access control with organization hierarchy table, full Kanban board with drag-and-drop functionality, Swagger/OpenAPI documentation, and comprehensive README documentation.

### Lower Bound (Minimum Acceptable Scope)
The implementation includes Spring Boot REST API with basic authentication, React frontend with essential views, MySQL database integration, unified port serving both frontend and backend, email verification code sending, basic role hierarchy (Admin/Manager/User), simple Kanban board with status columns, and basic README with setup instructions.

### Allowed Choices
- Can use: Spring Boot 3.x, Spring Security with JWT, Spring Data JPA, React 18+, MySQL 8.x, Swagger/OpenAPI 3.x
- Cannot use: Other backend frameworks (not Spring Boot), Other databases (not MySQL), Frontend frameworks other than React

> **Note on Deterministic Designs**: The draft specifies Spring Boot backend, MySQL database, and React frontend - these choices are fixed and reflected in the path boundaries.

## Feasibility Hints and Suggestions

> **Note**: This section is for reference and understanding only. These are conceptual suggestions, not prescriptive requirements.

### Conceptual Approach
A monolithic Spring Boot application serves both the REST API and static React files. Email verification uses time-limited codes stored in database. Organization hierarchy implemented as self-referencing user table (manager_id foreign key). Kanban board uses task table with status column mapped to UI columns.

### Relevant References
- Spring Boot serving static content: `src/main/resources/static/`
- Spring Security configuration: `SecurityConfig.java`
- JPA entities: `User.java`, `Task.java`, `Role.java`
- React routing: `App.js` with react-router-dom

## Dependencies and Sequence

### Milestones
1. **Foundation Setup**: Create Spring Boot project structure, configure MySQL connection, set up React frontend with build tooling
2. **Authentication Module**: Implement user registration, email verification, login with JWT, password reset flow
3. **Organization Module**: Implement role management, user hierarchy, admin user removal functionality
4. **Task Kanban Module**: Implement task CRUD, Kanban board UI, task assignment based on hierarchy
5. **Integration and Documentation**: Unified port deployment, Swagger documentation, README

## Task Breakdown

| Task ID | Description | Target AC | Tag (`coding`/`analyze`) | Depends On |
|---------|-------------|-----------|----------------------------|------------|
| task1 | Set up Spring Boot project with dependencies and MySQL configuration | AC-5 | coding | - |
| task2 | Create React frontend project structure with Vite/CRA | AC-4 | coding | - |
| task3 | Implement user registration with email verification code | AC-1 | coding | task1 |
| task4 | Implement JWT-based login and authentication | AC-1 | coding | task3 |
| task5 | Configure email service with SMTP properties | AC-1.1 | coding | task1 |
| task6 | Create role and organization hierarchy data models | AC-2 | coding | task1 |
| task7 | Implement role assignment and hierarchy queries | AC-2 | coding | task6 |
| task8 | Implement admin user removal functionality | AC-2 | coding | task7 |
| task9 | Create task data model with status enum | AC-3 | coding | task1 |
| task10 | Implement task CRUD APIs | AC-3 | coding | task9 |
| task11 | Build Kanban board React component | AC-3 | coding | task2, task10 |
| task12 | Implement task assignment based on hierarchy | AC-3 | coding | task7, task10 |
| task13 | Configure unified port deployment (Spring Boot + React static) | AC-4 | coding | task2, task11 |
| task14 | Add Swagger/OpenAPI documentation | AC-4 | coding | task1 |
| task15 | Write comprehensive README.md | AC-6 | coding | task13 |

## Claude-Codex Deliberation

### Agreements
- Single-port deployment approach is feasible with Spring Boot serving static React assets
- Spring Security + JWT is the recommended authentication approach
- Role-based access control with organization hierarchy requires careful design
- Email service introduces operational complexity that needs configuration management

### Resolved Disagreements
- None - first-pass analysis identified areas requiring clarification but no disagreements

### Convergence Status
- Final Status: `partially_converged` (direct mode - skipped convergence loop)

## Pending User Decisions

- DEC-1: Email Provider Configuration
  - Claude Position: Use Spring Boot's JavaMailSender with configurable SMTP properties (Gmail, corporate email, etc.)
  - Codex Position: Recommend using SendGrid or similar email API service for production reliability
  - Tradeoff Summary: Built-in SMTP is simpler but requires user to configure mail server; external API adds dependency but improves deliverability
  - Decision Status: PENDING

- DEC-2: Organization Hierarchy Depth Limits
  - Claude Position: Allow unlimited hierarchy depth via self-referencing manager_id
  - Codex Position: Consider limiting hierarchy depth to 3-4 levels for practical management
  - Tradeoff Summary: Unlimited depth is more flexible but may create complex queries; limited depth simplifies UI and permissions
  - Decision Status: PENDING

- DEC-3: Kanban Board Features
  - Claude Position: Basic columns (To Do, In Progress, Done) with drag-and-drop
  - Codex Position: Add additional columns like "Review", "Blocked" and features like subtasks, due dates
  - Tradeoff Summary: Basic board meets minimum requirements; extended features add complexity but improve usability
  - Decision Status: PENDING

## Implementation Notes

### Code Style Requirements
- Implementation code and comments must NOT contain plan-specific terminology such as "AC-", "Milestone", "Step", "Phase", or similar workflow markers
- These terms are for plan documentation only, not for the resulting codebase
- Use descriptive, domain-appropriate naming in code instead

--- Original Design Draft Start ---

# Requirement

现在我想写一个java基于springboot的后端应用，需要有swagger文档；带有前端页面，启动后都从统一端口暴露服务；项目的主要需求是：1.用于企业员工管理 2.支持员工邮箱注册账号，邮箱登录，邮箱服务于留在配置文件配置后运行代码就可以发送验证码 3.用户分角色，如 ceo，cto，程序员等有组织结构；管理员可以剔除用户 4.任务看板，高一级的用户可以给下级安排任务，并且有看板，自己的任务，自己给别人分配的任务 4.数据库使用mysql，前端使用react

SpringBoot托管，可自定义角色，看板按照常见的看板进行设计就行

---

## Standard Deliverables (mandatory for every project)

- **README.md** — must be included at the project root with: project title & description, prerequisites, installation steps, usage examples with code snippets, configuration options, and project structure overview.
- **Git commits** — use conventional commit prefix `feat:` for all commits.

--- Original Design Draft End ---