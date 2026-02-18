<div align="center">
  <img src="assets/images/imai-group-logo.jpg" alt="Imai Group Company Logo" width="200" height="auto">
</div>

# 🚀 Full Stack Web Development Assessment - Imai Group Company

## 🧠 AI Prompt Enhancement System

---

## 🎯 Project Overview

Develop a small full-stack web application that integrates an AI API to provide:

- ⚡ Final optimized prompts on demand for image/video generation

This assignment focuses on evaluating your full-stack development skills, API integration, and architecture decisions, not building a complete production AI system.

## 🎯 Project Goal

Build a small full-stack system that uses an LLM to improve user prompts for better image or video generation quality.

The app should:

- Generate a final optimized prompt on demand
- Support two enhancement modes: Image Prompt Enhancement and Video Prompt Enhancement
- Return output formatted for image/video tools (for example: style, camera, lighting, negative prompt)

Success means the final prompt is:

- Clearer
- More detailed
- More generation-ready than the original input

You can use a free Google Gemini model for this assessment.  
Reference: https://ai.google.dev/gemini-api/docs

---

## ⚠️ Important Note: Partial Completion is Acceptable

You don't need to complete every feature.

What we're looking for:

- Your coding style and architecture decisions
- Clean separation of concerns
- How you approach async workflows
- Quality over quantity

Feel free to:

- Implement only core features
- Focus on areas where you want to showcase your skills
- Document what you would improve with more time

### Minimum Pass Scope

At minimum, the submission should include:

- Working prompt enhancement flow with final optimized prompt output
- Basic loading and error states in the UI
- Clear setup instructions to run locally

---

## 📋 Functional Requirements

### 1️⃣ Prompt Enhancement Flow

When the user clicks Generate:

- Select enhancement mode (Image or Video)
- Send full input to backend API
- Call AI service
- Return finalized optimized prompt

### 2️⃣ User Experience

- Loading state during requests
- Error handling with clear feedback
- Basic responsive layout
- Clear mode selection between image and video enhancement

UI design is not the focus.

---

## 🛠 Technical Requirements

You may use any tech stack you are comfortable with.

Our current internal environment (for context only, not required) includes:

- Frontend: Next.js / React
- Backend/API: ElysiaJS or FastAPI (Python)
- Database: PostgreSQL
- Containerization: Docker

---

## 📊 Evaluation Criteria

### 🧱 Architecture & API Design (30%)

- Clear separation between frontend, backend API, and LLM integration logic
- Proper request validation
- Consistent API responses

### ⚙️ Fullstack Implementation (25%)

- Prompt enhancement flow implemented
- Image prompt enhancement mode implemented
- Video prompt enhancement mode implemented
- Async request handling
- Output is useful for image/video generation use cases

### 🧼 Code Quality (15%)

- Clean folder structure
- Maintainable components
- Readable code

### 🎨 UX Implementation (10%)

- Loading indicators
- Error messaging
- Clear display of final optimized prompt
- Clear indication of selected mode (image/video)

### 📚 Documentation (10%)

- Clear README
- Setup instructions
- Explanation of design decisions

### 🧪 Testing & Reliability (10%)

- Core flow covered by automated tests
- Stable behavior for async calls and failures
- Clear instructions to run tests
- Edge cases covered (empty input, API failures)
- Mode-specific behavior covered (image vs video enhancement)

### 🏆 Bonus Points (Optional)

- Streaming AI response
- Simple caching
- Docker setup
- Live deployment
- Structured output for image/video prompt controls (style, camera, lighting, negative prompt)

Bonus scoring guidance:

- Optional checklist items contribute to bonus consideration
- Bonus points can improve ranking but are not required for a passing submission

---

## 🧭 User Flow Diagram

Use this flowchart as the primary implementation guide for behavior and sequence.
API design details (routes, payload shape, status codes, and service boundaries) are intentionally left open for you to design.

```mermaid
flowchart TD

A[User opens page] --> B[User enters prompt]
B --> C[User selects mode: Image or Video]
C --> D{User clicks Generate}
D --> E[Request Generate API]
E --> F[Backend Validate]
F --> G[LLM API]
G --> H[Return Optimized Prompt]
H --> I[Display Result Panel]
```

---

## 📝 Submission Guidelines

### Repository Requirements

- Public Git repository
- Clear commit history
- Descriptive repo name

Example: `ai-prompt-enhancement-assignment`

### Submission

Please include:

- Repository URL
- Brief explanation of your implementation approach
- Any notes or tradeoffs

#### How to Submit

1. Send your submission email to `kittisup@imaigroup.ai`.
2. Use subject: `Full Stack Assessment Submission - [Your Name]`.
3. Include all items listed above and ensure your repository is public.

### Submission Checklist

#### Required Checklist

- [ ] Core functional requirements implemented (prompt enhancement flow)
- [ ] Image and video enhancement modes implemented
- [ ] Code linting and formatting applied
- [ ] API documentation complete (OpenAPI/Swagger or equivalent)
- [ ] README with setup instructions
- [ ] Public repository created and accessible
- [ ] Email submission sent with required information

#### Optional Checklist

- [ ] Docker setup working locally
- [ ] CI/CD pipeline configured
- [ ] Live demo deployed and accessible
- [ ] Security measures implemented
- [ ] Accessibility requirements met

Optional checklist items map to bonus scoring in the evaluation section.

---

## ⏰ Timeline

- **Estimated effort**: 5-7 focused hours
- **Suggested timeline**: Submit within 5 days of the assignment date
- **Extensions**: Available upon request (up to a total of 7 days from assignment date)

---

## 📞 Support

For questions or clarifications about the assessment:

- Email: kittisup@imaigroup.ai
- Website: https://imaigroup.ai/

---

![Fun GIF](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExdHB2OXNibXFpd3VmODQ1ZGprMXJnY2cwYnNmbDlubGI0ZTRuenZxdiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/fADf4RUs3hUFvHz18o/giphy.gif)

**ALL Good Sir 🫡**
