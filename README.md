# Intelligent Task Manager -Tareo-Suite

It's a complete task and project management system developed in Angular, designed for organizations that need a powerful and flexible tool to manage their work efficiently.

## 🚀 Main Features

### Organizational Hierarchy Structure
Tareo Suite uses a 5-level organizational architecture that allows for clear and scalable organization:

```
📋 Workspace

└── 🏢 Space

└── 📁 Folder

└── 📝 List

└── ✅ Task
```

### Multiple Management Views
- **📋 List View**: Traditional task management with columns by status
- **📅 Calendar View**: Temporal visualization of tasks and deadlines
- **📊 Gantt View**: Planning and tracking of projects with dependencies

### Advanced Task Management
- ✅ **Statuses Customizable statuses: Open, In Progress, Locked, Completed
- 🎯 **Priorities**: Low, Medium, High
- 👥 **Team Assignment**: Multi-user collaboration
- 📝 **Comments and detailed descriptions**
- ⏱️ **Time tracking** with duration in hours
- 🏷️ **Tags and categorization**
- 📈 **Visual progress** with percentages

### Collaboration and Teams
- 👥 **Team management** and member assignment
- 🔐 **Authentication system** with JWT
- 👤 **Custom user profiles**
- 📧 **Inbox** for notifications

## 🛠️ Technologies Used

- **Frontend**: Angular 16.2 + TypeScript
- **UI/UX**: Angular Material + Bootstrap 5 + Bootstrap Icons
- **Authentication**: JWT (@auth0/angular-jwt)
- **Internationalization**: ngx-translate
- **Calendar**: angular-calendar + date-fns
- **Gantt**: @worktile/gantt
- **Visuals**: html2canvas for screenshots
- **UUID**: Unique identifier generation

## 📦 Installation and Configuration

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn
- Angular CLI 16.2.16

### Installation
```bash
# Clone the repository
git clone https://github.com/JhSebastianDev/TareoSuite.git
cd workspaces

# Install dependencies
npm install

# Start the development server
npm start
```

The application will be available at `http://localhost:4200/`

## 🏗️ Project Architecture

```
src/
├── app/
│ ├── components/
│ │ ├── core/ # Core components (header, sidebar, spaces-tree)
│ │ ├── pages/ # Main pages (home, login, task, etc.)
│ │ ├── views/ # Task views (list, calendar, gantt)
│ │ ├── modals/ # Reusable modals
│ │ └── shared/ # Shared components
│ ├── models/ # Interfaces and data models
│ ├── service/
│ │ ├── core/ # Basic services (auth, etc.)
│ │ └── features/ # Services by functionality
│ └── app-routing.module.ts
```

## 🎯 Functionalities by Module

### 🏢 Workspace Management
- Workspace creation and editing
- Hierarchical organization of workspaces
- Permission configuration per workspace

### 📁 Folder and List Management
- Creation of themed folders
- Customizable lists per folder
- Configurable status templates

### ✅ Task Management
- Quick creation with intuitive forms
- Online property editing
- Drag & drop between statuses
- Advanced filters by date, priority, assigned
- Time search real

### 👥 Team Management
- Team creation and administration
- Task assignment to members
- Workload tracking

## 🚀 Available Scripts

```bash
# Development
npm start # Development server
npm run watch # Watch mode build

# Production
npm run build # Production build

# Testing
npm test # Run unit tests

# Angular CLI
ng generate component component-name
ng generate service service-name
```

## 🎨 Customization

### Themes and Styles
- Modify CSS variables in `src/styles.scss`
- Customize Angular Material themes
- Configure Bootstrap colors

### State Templates
- Configure custom states per project
- Define specific workflows
- Create reusable templates

## 📄 License

This project is under The MIT license. See the `LICENSE` file for more details.

## 👨‍💻 Developed by

**Jsebastian1309** - [GitHub](https://github.com/JhSebastianDev)

---

## 📚 Angular Technical Documentation

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 16.2.16.

### Angular CLI Commands

#### Development Server
```bash
ng serve
```
Navigate to `http://localhost:4200/`. The application will automatically reload if you change source files.


#### Code Generation
```bash
ng generate component component-name
ng generate directive|pipe|service|class|guard|interface|enum|module
```

#### Build
```bash
ng build
```
Build artifacts will be stored in the `dist/` directory.

#### Te# Intelligent Task Manager -Tareo-Suite

It's a complete task and project management system developed in Angular, designed for organizations that need a powerful and flexible tool to manage their work efficiently.

## 🚀 Main Features

### Organizational Hierarchy Structure
Tareo Suite uses a 5-level organizational architecture that allows for clear and scalable organization:

```
📋 Workspace

└── 🏢 Space

└── 📁 Folder

└── 📝 List

└── ✅ Task
```

### Multiple Management Views
- **📋 List View**: Traditional task management with columns by status
- **📅 Calendar View**: Temporal visualization of tasks and deadlines
- **📊 Gantt View**: Planning and tracking of projects with dependencies

### Advanced Task Management
- ✅ **Statuses Customizable statuses: Open, In Progress, Locked, Completed
- 🎯 **Priorities**: Low, Medium, High
- 👥 **Team Assignment**: Multi-user collaboration
- 📝 **Comments and detailed descriptions**
- ⏱️ **Time tracking** with duration in hours
- 🏷️ **Tags and categorization**
- 📈 **Visual progress** with percentages

### Collaboration and Teams
- 👥 **Team management** and member assignment
- 🔐 **Authentication system** with JWT
- 👤 **Custom user profiles**
- 📧 **Inbox** for notifications

## 🛠️ Technologies Used

- **Frontend**: Angular 16.2 + TypeScript
- **UI/UX**: Angular Material + Bootstrap 5 + Bootstrap Icons
- **Authentication**: JWT (@auth0/angular-jwt)
- **Internationalization**: ngx-translate
- **Calendar**: angular-calendar + date-fns
- **Gantt**: @worktile/gantt
- **Visuals**: html2canvas for screenshots
- **UUID**: Unique identifier generation

## 📦 Installation and Configuration

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn
- Angular CLI 16.2.16

### Installation
```bash
# Clone the repository
git clone https://github.com/JhSebastianDev/TareoSuite.git
cd workspaces

# Install dependencies
npm install

# Start the development server
npm start
```

The application will be available at `http://localhost:4200/`

## 🏗️ Project Architecture

```
src/
├── app/
│ ├── components/
│ │ ├── core/ # Core components (header, sidebar, spaces-tree)
│ │ ├── pages/ # Main pages (home, login, task, etc.)
│ │ ├── views/ # Task views (list, calendar, gantt)
│ │ ├── modals/ # Reusable modals
│ │ └── shared/ # Shared components
│ ├── models/ # Interfaces and data models
│ ├── service/
│ │ ├── core/ # Basic services (auth, etc.)
│ │ └── features/ # Services by functionality
│ └── app-routing.module.ts
```

## 🎯 Functionalities by Module

### 🏢 Workspace Management
- Workspace creation and editing
- Hierarchical organization of workspaces
- Permission configuration per workspace

### 📁 Folder and List Management
- Creation of themed folders
- Customizable lists per folder
- Configurable status templates

### ✅ Task Management
- Quick creation with intuitive forms
- Online property editing
- Drag & drop between statuses
- Advanced filters by date, priority, assigned
- Time search real

### 👥 Team Management
- Team creation and administration
- Task assignment to members
- Workload tracking

## 🚀 Available Scripts

```bash
# Development
npm start # Development server
npm run watch # Watch mode build

# Production
npm run build # Production build

# Testing
npm test # Run unit tests

# Angular CLI
ng generate component component-name
ng generate service service-name
```

## 🎨 Customization

### Themes and Styles
- Modify CSS variables in `src/styles.scss`
- Customize Angular Material themes
- Configure Bootstrap colors

### State Templates
- Configure custom states per project
- Define specific workflows
- Create reusable templates

## 📄 License

This project is under The MIT license. See the `LICENSE` file for more details.

## 👨‍💻 Developed by

**Jsebastian1309** - [GitHub](https://github.com/JhSebastianDev)

---

## 📚 Angular Technical Documentation

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 16.2.16.

### Angular CLI Commands

#### Development Server
```bash
ng serve
```
Navigate to `http://localhost:4200/`. The application will automatically reload if you change source files.


#### Code Generation
```bash
ng generate component component-name
ng generate directive|pipe|service|class|guard|interface|enum|module
```

#### Build
```bash
ng build
```
Build artifacts will be stored in the `dist/` directory.

#### Te# Intelligent Task Manager -Tareo-Suite

It's a complete task and project management system developed in Angular, designed for organizations that need a powerful and flexible tool to manage their work efficiently.

## 🚀 Main Features

### Organizational Hierarchy Structure
Tareo Suite uses a 5-level organizational architecture that allows for clear and scalable organization:

```
📋 Workspace

└── 🏢 Space

└── 📁 Folder

└── 📝 List

└── ✅ Task
```

### Multiple Management Views
- **📋 List View**: Traditional task management with columns by status
- **📅 Calendar View**: Temporal visualization of tasks and deadlines
- **📊 Gantt View**: Planning and tracking of projects with dependencies

### Advanced Task Management
- ✅ **Statuses Customizable statuses: Open, In Progress, Locked, Completed
- 🎯 **Priorities**: Low, Medium, High
- 👥 **Team Assignment**: Multi-user collaboration
- 📝 **Comments and detailed descriptions**
- ⏱️ **Time tracking** with duration in hours
- 🏷️ **Tags and categorization**
- 📈 **Visual progress** with percentages

### Collaboration and Teams
- 👥 **Team management** and member assignment
- 🔐 **Authentication system** with JWT
- 👤 **Custom user profiles**
- 📧 **Inbox** for notifications

## 🛠️ Technologies Used

- **Frontend**: Angular 16.2 + TypeScript
- **UI/UX**: Angular Material + Bootstrap 5 + Bootstrap Icons
- **Authentication**: JWT (@auth0/angular-jwt)
- **Internationalization**: ngx-translate
- **Calendar**: angular-calendar + date-fns
- **Gantt**: @worktile/gantt
- **Visuals**: html2canvas for screenshots
- **UUID**: Unique identifier generation

## 📦 Installation and Configuration

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn
- Angular CLI 16.2.16

### Installation
```bash
# Clone the repository
git clone https://github.com/JhSebastianDev/TareoSuite.git
cd workspaces

# Install dependencies
npm install

# Start the development server
npm start
```

The application will be available at `http://localhost:4200/`

## 🏗️ Project Architecture

```
src/
├── app/
│ ├── components/
│ │ ├── core/ # Core components (header, sidebar, spaces-tree)
│ │ ├── pages/ # Main pages (home, login, task, etc.)
│ │ ├── views/ # Task views (list, calendar, gantt)
│ │ ├── modals/ # Reusable modals
│ │ └── shared/ # Shared components
│ ├── models/ # Interfaces and data models
│ ├── service/
│ │ ├── core/ # Basic services (auth, etc.)
│ │ └── features/ # Services by functionality
│ └── app-routing.module.ts
```

## 🎯 Functionalities by Module

### 🏢 Workspace Management
- Workspace creation and editing
- Hierarchical organization of workspaces
- Permission configuration per workspace

### 📁 Folder and List Management
- Creation of themed folders
- Customizable lists per folder
- Configurable status templates

### ✅ Task Management
- Quick creation with intuitive forms
- Online property editing
- Drag & drop between statuses
- Advanced filters by date, priority, assigned
- Time search real

### 👥 Team Management
- Team creation and administration
- Task assignment to members
- Workload tracking

## 🚀 Available Scripts

```bash
# Development
npm start # Development server
npm run watch # Watch mode build

# Production
npm run build # Production build

# Testing
npm test # Run unit tests

# Angular CLI
ng generate component component-name
ng generate service service-name
```

## 🎨 Customization

### Themes and Styles
- Modify CSS variables in `src/styles.scss`
- Customize Angular Material themes
- Configure Bootstrap colors

### State Templates
- Configure custom states per project
- Define specific workflows
- Create reusable templates

## 📄 License

This project is under The MIT license. See the `LICENSE` file for more details.

## 👨‍💻 Developed by

**Jsebastian1309** - [GitHub](https://github.com/JhSebastianDev)

---

## 📚 Angular Technical Documentation

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 16.2.16.

### Angular CLI Commands

#### Development Server
```bash
ng serve
```
Navigate to `http://localhost:4200/`. The application will automatically reload if you change source files.


#### Code Generation
```bash
ng generate component component-name
ng generate directive|pipe|service|class|guard|interface|enum|module
```

#### Build
```bash
ng build
```
Build artifacts will be stored in the `dist/` directory.

#### Unit Tests
```bash
`ng test`
```
Run unit tests via Karma (https://karma-runner.github.io).

### End-to-End Tests
```bash
```
Run end-to-end (e2e) tests via your platform of choice. To use this command, you first need to add a package that implements e2e testing capabilities.

#### Additional Help
For more help with the Angular CLI, use `ng help` or review the Angular CLI Overview and Command Reference (https://angular.io/cli).
