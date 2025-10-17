# 📚 Interactive Study Guide Quiz

An interactive, one-question-at-a-time quiz application built with React and TypeScript. Perfect for self-paced learning with immediate feedback and progress tracking. Designed for the GitHub Copilot Certification exam, but easily customizable for any subject.

## 🎯 Features

- **One-Question-at-a-Time Format**: Focus on individual questions with instant feedback
- **Domain Filtering**: Study by specific topics or domains
- **Immediate Feedback**: See explanations right after answering
- **Score Tracking**: Monitor your progress throughout the quiz
- **Shuffled Questions & Choices**: Randomized order ensures you're really learning
- **Incorrect Answer Review**: Automatically compiled summary of wrong answers at the end
- **Reshuffle & Restart**: Multiple ways to practice with fresh randomization

## 🚀 Quick Start

### Prerequisites
- Node.js (v14+)
- npm or yarn

### Installation

```bash
# Navigate to the project directory
cd copilot-quiz

# Install dependencies
npm install

# Start the development server
npm start
```

The application will open at [http://localhost:3000](http://localhost:3000)

### Build for Production

```bash
npm run build
```

## 📖 Using the Quiz

1. **Select a Domain** (optional): Filter questions by topic using the dropdown
2. **Answer Questions**: Click to select an answer option
3. **Check Your Answer**: Click "Check answer" to see if you're correct
4. **Review Explanation**: Read the explanation for each question
5. **Move to Next**: Click "Next" to continue
6. **Review Incorrect Answers**: After finishing, see a summary of wrong answers

### Buttons & Controls

- **Reshuffle**: Randomize questions and choices again
- **Restart**: Return to the first question (keeps current shuffle order)
- **Try Again (reshuffle)**: After finishing, shuffle everything and start over
- **Restart (same order)**: After finishing, restart with the same question order

---

## 🛠️ Creating Your Own Study Guide

This application makes it easy to create custom study guides using AI tools like GitHub Copilot. Here's how:

### Step 1: Gather Your Study Material

Start with source material like:
- Official documentation
- Course materials or textbooks
- Training videos or transcripts
- Study guides or syllabi

### Step 2: Use AI to Generate Questions

Use GitHub Copilot, ChatGPT, or Claude to help create questions. Here's an example prompt:

```
I have the following study material on [TOPIC]:

[Paste your material here]

Please generate 5-10 multiple-choice questions that:
1. Cover key concepts and learning objectives
2. Have 4 possible answers each
3. Include one clearly correct answer
4. Avoid trick questions or ambiguous wording
5. Come with a brief explanation of why the answer is correct

Format the output as a JSON array with objects containing:
- question: string
- choices: array of 4 strings
- answer: index (0-3) of the correct choice
- explanation: string
```

### Step 3: Organize into Domains

Group related questions into learning domains/topics. For example:
- Domain 1: Fundamentals
- Domain 2: Advanced Concepts
- Domain 3: Best Practices
- etc.

### Step 4: Add Questions to the Quiz

Open `src/App.tsx` and locate the `QUESTION_BANK` array. Add your questions following this structure:

```typescript
{
  id: "unique-id",
  domain: "Your Domain Name",
  question: "Your question text here?",
  choices: [
    "Option A",
    "Option B",
    "Option C",
    "Option D"
  ],
  answer: 1,  // Index of correct answer (0-3)
  explanation: "Why this is the correct answer and what you should understand..."
}
```

### Step 5: Test and Refine

1. Run `npm start` to test your quiz
2. Go through all questions and verify answers are correct
3. Use the "Review incorrect answers" section to catch any mistakes
4. Refine questions that seem ambiguous or unclear
5. Add more questions as needed

### Step 6: Deploy (Optional)

To share your study guide:

```bash
npm run build
# Deploy the build/ folder to GitHub Pages, Netlify, Vercel, or any static host
```

---

## 📋 Example: Using Copilot to Generate Questions

### Prompt Template

```
Based on this study material, create multiple-choice questions:

[MATERIAL]

Requirements:
- Generate 10 questions covering key concepts
- Each question has 4 distinct options
- The correct answer should be defensible but not obvious
- Include a brief explanation (1-2 sentences) explaining the correct answer
- Organize questions into learning domains

Output format (JSON):
{
  "domain": "Domain Name",
  "questions": [
    {
      "id": "q1",
      "question": "Question text?",
      "choices": ["A", "B", "C", "D"],
      "answer": 0,
      "explanation": "Why A is correct..."
    }
  ]
}
```

### Tips for Better AI-Generated Questions

1. **Be Specific**: Provide context and learning objectives
2. **Show Examples**: Include sample questions you like to guide style
3. **Iterate**: Ask Copilot to refine questions that seem unclear
4. **Validate Answers**: Always double-check that the marked answer is actually correct
5. **Diversify Difficulty**: Mix easy questions to build confidence with harder ones to challenge deeper understanding
6. **Vary Question Types**: Use "which statement", "why", "what", "how" differently
7. **Avoid Negatives**: Don't use "which is NOT true" unless necessary

---

## 🔧 Customization

### Change Quiz Styling

The quiz uses Tailwind CSS. Modify styles in:
- `src/index.css` - Global styles
- `src/App.css` - Component-specific styles
- Component files in `src/components/ui/`

### Modify Question Bank Structure

Edit the `QUESTION_BANK` constant in `src/App.tsx` to add or remove fields.

### Add New Features

Some ideas:
- Time-based challenges (answer all questions in X seconds)
- Difficulty levels
- Question categories with progress tracking
- Export results as PDF
- Spaced repetition system
- Leaderboard/scoring system

---

## 📦 Built With

- **React 19** - UI library
- **TypeScript** - Type-safe JavaScript
- **Tailwind CSS** - Utility-first CSS
- **Framer Motion** - Smooth animations
- **Lucide React** - Icon library

## 📄 License

This project is open source and available for educational use.

## 💡 Tips for Effective Learning

1. **Answer Honestly**: Don't peek at the explanation before checking
2. **Review Thoroughly**: Read explanations even for correct answers
3. **Reshuffle Regularly**: Test your knowledge with different orderings
4. **Track Progress**: Monitor improvement over multiple attempts
5. **Deep Learning**: Use the review section to study weak areas
6. **Spaced Practice**: Return to the quiz days or weeks later

---

## 🤝 Contributing

Found a mistake in a question? Have a better explanation? Feel free to improve the study guide!

---

Happy studying! 🎓


### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
