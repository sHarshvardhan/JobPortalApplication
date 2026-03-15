# ⚡ Job Portal Application

A full-stack web application for browsing, posting, and managing job listings — built with **React.js** on the frontend and **Spring Boot + JPA** on the backend.

---

## 📸 Features

- 🔍 **Real-time keyword search** across job titles and descriptions
- 📋 **Browse all job listings** in a responsive card-based layout
- ➕ **Post new jobs** with profile, description, experience, and tech stack
- ✏️ **Edit existing listings** with pre-populated form fields fetched from the backend
- 🗑️ **Delete job posts** directly from the listing view
- 📬 **Contact page** with a feedback form

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | UI framework |
| Material UI (MUI) | Component library & styling |
| Axios | HTTP client for API calls |
| React Router DOM | Client-side routing |

### Backend
| Technology | Purpose |
|---|---|
| Spring Boot | REST API framework |
| Spring Data JPA | ORM & database interaction |
| Lombok | Boilerplate reduction (getters, setters, constructors) |
| Jakarta Persistence | Entity mapping |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- **Java 17+**
- **Node.js 16+** and **npm**
- **Maven**
- A running relational database (e.g. MySQL, PostgreSQL, or H2 for local dev)

---

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/sHarshvardhan/JobPortalApplication.git
   cd JobPortalApplication
   ```

2. **Configure your database** in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/jobportal
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   ```

3. **Run the application**
   ```bash
   mvn spring-boot:run
   ```

   The backend will start at `http://localhost:8080`

4. **(Optional) Load sample data** by hitting:
   ```
   GET http://localhost:8080/load
   ```

---

### Frontend Setup

1. **Navigate to the frontend directory**
   ```bash
   cd job-portal/frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

   The app will open at `http://localhost:3000`

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/jobPosts` | Fetch all job listings |
| `GET` | `/jobPost/{postId}` | Fetch a single job by ID |
| `GET` | `/jobPosts/keyword/{keyword}` | Search jobs by keyword |
| `POST` | `/jobPost` | Create a new job post |
| `PUT` | `/jobPost` | Update an existing job post |
| `DELETE` | `/jobPost/{postId}` | Delete a job post by ID |
| `GET` | `/load` | Seed database with sample job data |

---

## 🗃️ Data Model

### JobPost Entity

```java
@Entity
public class JobPost {
    @Id
    private int postId;
    private String postProfile;       // Job title
    private String postDesc;          // Job description
    private Integer reqExperience;    // Years of experience required
    private List<String> postTechStack; // Required skills/technologies
}
```

---

## 🔍 How Keyword Search Works

The search feature uses a custom Spring Data JPA query in `JobRepo.java`:

```java
List<JobPost> findByPostProfileContainingOrPostDescContaining(String postProfile, String postDesc);
```

This searches **both** the job title and description simultaneously for the given keyword, triggered automatically on the frontend after the user types more than 2 characters.

---

## 📌 Pages & Navigation

| Route | Component | Description |
|---|---|---|
| `/` | `AllPosts` | Browse all jobs with real-time search |
| `/create` | `Create` | Form to post a new job |
| `/edit` | `Edit` | Pre-populated form to update a job |
| `/contact` | `Contact` | Contact / feedback form |

---

## 👨‍💻 Author

**Harsh Vardhan Shukla**
- 📧 [sharshvardhan2003@gmail.com](mailto:sharshvardhan2003@gmail.com)


## 📄 License

This project is open source and available under the [MIT License](LICENSE).

