# Integrating GenAI into Daily Work: A Practical Case Study

> **A comprehensive framework and case study demonstrating how to effectively integrate Generative AI into daily workflows, with a focus on selective delegation, risk management, and building AI-friendly solutions.**

## 📋 Overview

This case study presents a systematic approach to integrating Generative AI (GenAI) into daily work routines. Through a real-world example of building a **Gmail Prioritizer** tool, we explore the complete lifecycle of GenAI integration—from identifying workflow bottlenecks to implementing observability and risk management.

### Key Highlights

- **Selective Delegation**: Learn when and how to delegate tasks to AI effectively
- **Risk Management**: Implement fail-fast mechanisms and cost control strategies
- **Document Management**: Build AI-friendly documentation for better tool integration
- **Assessment Mechanisms**: Establish success criteria and testing frameworks
- **Observability**: Ensure failures are detected early and handled gracefully

## 🎯 Case Study: Gmail Prioritizer

### Problem Statement

As a Technical Program Manager (TPM), managing an overwhelming volume of emails disrupts deep work and critical thinking. The constant need to check emails creates context switching, reducing productivity and focus.

**Core Challenge**: How can we leverage GenAI to filter and prioritize emails automatically, allowing focus on high-value tasks while ensuring nothing critical is missed?

### Solution Approach

We built an automated Gmail prioritization system that:
1. Retrieves the latest emails from Gmail
2. Uses GPT-3.5-turbo to identify emails related to specific topics (e.g., GenAI)
3. Automatically marks important emails for priority inbox notifications
4. Runs every 5 minutes via Google Apps Script

## 🏗️ Framework: Five-Step Methodology

### Step 1: Identify Workflow Bottlenecks

**Principle**: Start with workflow optimization, not AI implementation.

#### Key Questions:
- What are your core competencies?
- What tasks hinder your growth and productivity?
- Which blockers can be addressed through delegation?

#### Example Analysis (TPM Role):
- **Core Competency**: Tracking, communicating, and negotiating at scale
- **Key Blockers**: Endless meetings, overwhelming IM messages, constant email checking

#### Solution Selection:
✅ **Delegate prioritization** to AI (first-round filtering)  
❌ **Avoid delegating** critical thinking or core communication tasks

**Key Learning**: AI is a method, not a goal. Focus on what to prioritize, not what to automate.

---

### Step 2: Explore Technical Feasibility

**Principle**: Assess technical options before committing to implementation.

#### Technical Route Selection

We evaluated multiple approaches:

1. **Google Apps Script** (Selected)
   - ✅ Native Gmail integration
   - ✅ Built-in scheduling
   - ✅ Simple setup
   - ❌ Limited complexity

2. **Python Script with Gmail API**
   - ✅ Flexible and powerful
   - ❌ Requires more setup
   - ❌ External scheduling needed

3. **Third-Party Automation Tools** (Zapier, etc.)
   - ✅ No programming required
   - ❌ Limited customizability
   - ❌ Subscription costs

#### Programmatic API Integration

**Challenge**: GPT's knowledge cutoff may not include latest API documentation.

**Solution**: Include API documentation or example code in prompts to enable GPT to learn on-the-fly.

```javascript
// Example: Invoking OpenAI API in Google Apps Script
function isGenAIEmail(email) {
  const openAiApiKey = 'YOUR_OPENAI_API_KEY';
  const truncatedBody = email.body.substring(0, 10000);

  const requestData = {
    model: "gpt-3.5-turbo",
    messages: [
      { "role": "user", "content": `Is this email related to Generative AI? Respond only "yes" or "no".\n\nEmail: ${truncatedBody}` }
    ],
    max_tokens: 10,
    temperature: 0
  };

  const options = {
    method: 'post',
    contentType: 'application/json',
    headers: { 'Authorization': `Bearer ${openAiApiKey}` },
    payload: JSON.stringify(requestData)
  };

  const response = UrlFetchApp.fetch('https://api.openai.com/v1/chat/completions', options);
  const jsonResponse = JSON.parse(response.getContentText());
  const reply = jsonResponse.choices[0].message.content.trim().toLowerCase();
  
  return reply === 'yes';
}
```

**Key Learning**: Document management is critical. Provide AI with precise documentation (code examples, API specs) to enable accurate code generation.

---

### Step 3: Explore Intelligence Feasibility

**Principle**: Verify AI can accomplish the task before full implementation.

#### Success Criteria Definition

Before building, we established clear success criteria:

- **Accuracy**: Correctly identify GenAI-related emails
- **Speed**: Respond within seconds
- **Relevance**: Handle both explicit and implicit mentions
- **False Positives/Negatives**: Minimize incorrect classifications

#### Test Cases

We created comprehensive test cases:

1. **Positive Case (Clear Mention)**: "Upcoming Generative AI Conference" → Expected: `true`
2. **Positive Case (Implicit)**: "New ML model that generates images" → Expected: `true`
3. **Negative Case**: "Office Picnic Next Week" → Expected: `false`
4. **Ambiguous Cases**: Vague subjects with relevant content, and vice versa
5. **Edge Cases**: Empty emails

#### Assessment Implementation

```javascript
function testIsGenAIEmail() {
  const testCases = [
    {
      description: "Positive Case (Clear Mention of GenAI)",
      input: {
        subject: "Upcoming Generative AI Conference",
        body: "Join us for a conference on generative AI..."
      },
      expected: true
    },
    // ... more test cases
  ];

  testCases.forEach((test, index) => {
    const result = isGenAIEmail(test.input);
    const passed = result === test.expected;
    Logger.log(`Test Case ${index + 1} - ${test.description}: ${passed ? "Passed" : "Failed"}`);
  });
}
```

**Key Learning**: Define success criteria and tests **before** implementation. This enables:
- Early validation of AI capabilities
- Quality guardrails for future changes
- Scalable delegation (others can contribute safely)

---

### Step 4: Build the Solution

With preparations complete, implementation becomes straightforward:

```javascript
function markGenAIMessagesAsImportant() {
  // Get the 10 latest threads
  var threads = GmailApp.getInboxThreads(0, 10);
  
  // Loop through each thread
  for (var i = 0; i < threads.length; i++) {
    var messages = threads[i].getMessages();
    
    // Loop through each message in the thread
    for (var j = 0; j < messages.length; j++) {
      var message = messages[j];
      var email = {
        body: message.getPlainBody()
      };
      
      // Check if the email is related to Generative AI
      if (isGenAIEmail(email)) {
        // Mark the message as important
        message.markImportant();
        Logger.log(`Marked as important: Subject - ${message.getSubject()}`);
      }
    }
  }
}
```

#### Automation Setup

- **Timer Trigger**: Configure Google Apps Script to run every 5 minutes
- **Failure Notifications**: Enable email notifications for script failures
- **Gmail Settings**: Configure priority inbox notifications

**Key Learning**: With proper preparation (steps 1-3), the actual building phase is straightforward and follows best practices.

---

### Step 5: Observability & Risk Management

**Principle**: The process doesn't end when the tool is deployed.

#### Fail Fast and Early

- **Failure Notifications**: Configure script failure alerts
- **Early Detection**: Test before deployment
- **Quick Iteration**: Fix issues immediately when detected

#### Cost Control

- **Decision Points**: Set time/cost limits before starting
- **Success Criteria**: Know when to stop iterating
- **Model Selection**: Use GPT-3.5-turbo instead of GPT-4 for cost efficiency

**Key Learning**: A wrong result is worse than no result. Always have observability to detect failures early.

---

## 💡 Key Learnings

### 1. Selective Delegation to AI

**Don't delegate everything.** Focus on:
- ✅ First-round prioritization and filtering
- ✅ Summarization and tracking
- ✅ Capturing potentially missed items
- ❌ Critical thinking and insights
- ❌ Core communication (drafting important emails)
- ❌ Tasks requiring deep domain expertise

### 2. Document Management

**AI is a translator** that needs:
- Your intention (natural language)
- Documentation describing the target (code examples, API docs)

**Best Practices**:
- Use code and comments directly in prompts
- Include sample code for deduction
- Create AI-friendly docstrings
- Maintain documentation for compound effects

### 3. Assessment Mechanisms

**Set success criteria before execution:**
- Define what "good" looks like upfront
- Create test cases to validate AI performance
- Use tests as guardrails for future changes
- Enable scalable delegation through clear criteria

### 4. Risk Management

**Two core principles:**
- **Fail Fast and Early**: Detect issues immediately
- **Cost Control**: Set limits before starting

**Applications**:
- Test hallucination-prone tasks early
- Use precise mode settings when accuracy matters
- Set time/cost budgets for exploratory work

### 5. Observability

**Always know when something fails:**
- Configure failure notifications
- Monitor for silent failures
- Prevent error propagation to dependent systems

---

## 🧠 Technical Insight: Think Like a Manager

The skills needed to effectively use GenAI mirror those of people management:

| Management Skill | GenAI Application |
|----------------|------------------|
| **Delegation** | Selective delegation to AI |
| **Communication** | Document management |
| **Performance Review** | Assessment mechanisms |
| **Risk Management** | Fail-fast strategies, cost control |
| **Team Building** | Building AI-friendly tools |

**Key Insight**: The most effective way to leverage GenAI may be through learning management principles rather than focusing solely on technical AI knowledge.

### Why This Matters

- **Versatility**: GenAI, like humans, can fit many scenarios
- **Uncertainty**: Requires judgment and communication skills
- **Delegation**: Needs clear instructions and success criteria
- **Assessment**: Requires evaluation and feedback mechanisms

---

## 🚀 Application to Other Domains

This framework applies beyond email prioritization:

- **Slack Message Filtering**: Prioritize messages from key stakeholders
- **Meeting Summaries**: Use Zoom AI Companion for less critical meetings
- **Document Analysis**: Feed project docs to AI for missed items
- **Code Review**: Use AI for first-pass code quality checks
- **Research**: Leverage AI for information gathering with verification

---

## 📊 Results & Impact

### Productivity Gains

- **Reduced Context Switching**: Focus on deep work without constant email checking
- **Faster Response Times**: Immediate notifications for important emails
- **Better Prioritization**: AI handles first-round filtering
- **Scalable Workflow**: Framework applies to multiple tools and scenarios

### Lessons Learned

1. **Start with workflow analysis**, not AI implementation
2. **Test early** to validate AI capabilities
3. **Document everything** for AI-friendly tooling
4. **Monitor continuously** for failures and improvements
5. **Think strategically** about what to delegate

---

## 🔧 Implementation Details

### Prerequisites

- Google Workspace account with Gmail access
- OpenAI API key
- Google Apps Script access

### Setup Steps

1. Create a new Google Apps Script project
2. Add the `isGenAIEmail()` function
3. Add the `markGenAIMessagesAsImportant()` function
4. Configure timer trigger (every 5 minutes)
5. Enable failure notifications
6. Configure Gmail priority inbox notifications

### Code Repository

A working implementation can be found at:
[Google Apps Script Project](https://script.google.com/d/1nh-56tMzreWtzg-Rl9a3LJNhM4t2MjyovRKWp6AJNXHCMoFKecWVbm2_/edit?usp=sharing)

---

## 🤔 Reflection Questions

1. **What areas in your daily work could benefit from GenAI?**
2. **How can you restructure your workflow around GenAI capabilities?**
3. **What tasks should you delegate vs. keep for yourself?**
4. **How will you measure success and detect failures?**

---

## 📚 Further Reading

- OpenAI API Documentation
- Google Apps Script Documentation
- Gmail API Reference
- Prompt Engineering Best Practices

---

## 👤 Author

**Boda Shen**  
Data Analyst | MA Art History SOAS University of London  
London, UK | [GitHub](https://github.com/Boda2021) | [LinkedIn](https://www.linkedin.com/in/boda-shen-483705154)

---

## 📝 License

This case study is provided for educational and portfolio purposes.

---

## 🙏 Acknowledgments

This case study is based on practical experience integrating GenAI into daily workflows. The framework emphasizes practical application over theoretical knowledge, focusing on management principles that enable effective AI delegation.

---

**Last Updated**: January 2026
