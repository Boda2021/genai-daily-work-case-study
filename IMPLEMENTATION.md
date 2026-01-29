# Implementation Guide: Gmail Prioritizer

## Complete Code Implementation

### Core Function: Email Classification

```javascript
/**
 * Determines if a given email is related to Generative AI by using OpenAI's GPT-3.5-turbo model.
 * 
 * @param {Object} email - The email object containing body as a string representing the email content.
 * @returns {boolean} - Returns true if the email is identified as related to Generative AI, otherwise false.
 * 
 * - The email object should have a body field that contains the text content of the email.
 * - The function sends up to the first 10,000 characters of the email body to the OpenAI API for classification.
 * - The classification is done by prompting the API to return "yes" or "no" based on relevance to Generative AI.
 * - Ensure the YOUR_OPENAI_API_KEY placeholder is replaced with an actual API key before using this function.
 */
function isGenAIEmail(email) {
  const openAiApiKey = 'YOUR_OPENAI_API_KEY'; // Replace with your OpenAI API key
  const truncatedBody = email.body.substring(0, 10000); // Truncate if over 10,000 characters

  const prompt = `
  The following email may or may not be related to Generative AI. Tell me "yes" if it is related, "no" if it isn't.
  Email content: "${truncatedBody}"
  `;

  const requestData = {
    model: "gpt-3.5-turbo",
    messages: [
      { "role": "user", "content": prompt }
    ],
    max_tokens: 10,
    temperature: 0
  };

  const options = {
    method: 'post',
    contentType: 'application/json',
    headers: {
      'Authorization': `Bearer ${openAiApiKey}`
    },
    payload: JSON.stringify(requestData)
  };

  const response = UrlFetchApp.fetch('https://api.openai.com/v1/chat/completions', options);
  const jsonResponse = JSON.parse(response.getContentText());
  const reply = jsonResponse.choices[0].message.content.trim().toLowerCase();

  return reply === 'yes';
}
```

### Main Function: Mark Important Emails

```javascript
/**
 * Reads the latest 10 Gmail messages and marks the relevant ones as important if they are related to GenAI.
 */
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

### Test Suite

```javascript
/**
 * Test suite for the isGenAIEmail function.
 */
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
    {
      description: "Positive Case (Implicit Mention of GenAI)",
      input: {
        subject: "New ML Model Release",
        body: "We have released a new machine learning model that generates images..."
      },
      expected: true
    },
    {
      description: "Negative Case (Unrelated Topic)",
      input: {
        subject: "Office Picnic Next Week",
        body: "Let's gather for a fun day at the park..."
      },
      expected: false
    },
    {
      description: "Ambiguous Case (Vague Subject, Relevant Content)",
      input: {
        subject: "Exciting News",
        body: "We have made significant advancements in deep learning..."
      },
      expected: true
    },
    {
      description: "Ambiguous Case (Relevant Subject, Unrelated Content)",
      input: {
        subject: "AI Innovations",
        body: "Join us for a team-building activity this weekend..."
      },
      expected: false
    },
    {
      description: "Edge Case (Empty Email)",
      input: {
        subject: "",
        body: ""
      },
      expected: false
    }
  ];

  testCases.forEach((test, index) => {
    const result = isGenAIEmail(test.input);
    const passed = result === test.expected;
    Logger.log(`Test Case ${index + 1} - ${test.description}: ${passed ? "Passed" : "Failed"}`);
    if (!passed) {
      Logger.log(`  Expected: ${test.expected}, Got: ${result}`);
    }
  });
}
```

## Setup Instructions

### 1. Create Google Apps Script Project

1. Go to [script.google.com](https://script.google.com)
2. Click "New Project"
3. Name your project "Gmail Prioritizer"

### 2. Add OpenAI API Key

1. Get your OpenAI API key from [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Replace `'YOUR_OPENAI_API_KEY'` in the `isGenAIEmail` function with your actual API key
3. **Security Note**: For production use, consider using Google Apps Script's Properties Service to store the API key securely

```javascript
// Better approach: Store API key in Properties Service
const openAiApiKey = PropertiesService.getScriptProperties().getProperty('OPENAI_API_KEY');
```

### 3. Set Up Timer Trigger

1. In Google Apps Script, click on the clock icon (Triggers) in the left sidebar
2. Click "Add Trigger" at the bottom right
3. Configure:
   - **Function to run**: `markGenAIMessagesAsImportant`
   - **Event source**: Time-driven
   - **Type of time-based trigger**: Minutes timer
   - **Minute interval**: Every 5 minutes
   - **Failure notification settings**: Notify me immediately

### 4. Configure Gmail Notifications

1. Open Gmail
2. Go to Settings → See all settings
3. Under "Desktop notifications", select "Important mail only"
4. Ensure Priority Inbox is enabled (Settings → Inbox → Priority Inbox)

### 5. Test the Implementation

1. Run `testIsGenAIEmail()` to verify the classification function works
2. Run `markGenAIMessagesAsImportant()` manually to test the full workflow
3. Check the execution log for any errors
4. Verify that important emails are marked correctly

## Customization Options

### Change Topic of Interest

To prioritize emails about a different topic, modify the prompt in `isGenAIEmail()`:

```javascript
const prompt = `
The following email may or may not be related to [YOUR TOPIC]. Tell me "yes" if it is related, "no" if it isn't.
Email content: "${truncatedBody}"
`;
```

### Adjust Number of Emails Checked

Change the number in `markGenAIMessagesAsImportant()`:

```javascript
var threads = GmailApp.getInboxThreads(0, 20); // Check 20 latest threads instead of 10
```

### Use Different GPT Model

Modify the model in `isGenAIEmail()`:

```javascript
model: "gpt-4", // More accurate but slower and more expensive
// or
model: "gpt-3.5-turbo", // Faster and cheaper, good for most cases
```

### Add Subject Line to Classification

Include the subject line in the classification:

```javascript
function isGenAIEmail(email) {
  // ... existing code ...
  const prompt = `
  The following email may or may not be related to Generative AI. Tell me "yes" if it is related, "no" if it isn't.
  Subject: "${email.subject}"
  Email content: "${truncatedBody}"
  `;
  // ... rest of function ...
}
```

## Troubleshooting

### Common Issues

1. **API Key Error**: Ensure your OpenAI API key is correct and has sufficient credits
2. **Quota Exceeded**: Check your OpenAI API usage limits
3. **Email Too Long**: The function truncates at 10,000 characters; adjust if needed
4. **Trigger Not Running**: Check trigger configuration and execution logs
5. **No Notifications**: Verify Gmail notification settings for priority inbox

### Debug Mode

Add logging to debug issues:

```javascript
function markGenAIMessagesAsImportant() {
  var threads = GmailApp.getInboxThreads(0, 10);
  Logger.log(`Found ${threads.length} threads`);
  
  for (var i = 0; i < threads.length; i++) {
    var messages = threads[i].getMessages();
    Logger.log(`Thread ${i}: ${messages.length} messages`);
    
    for (var j = 0; j < messages.length; j++) {
      var message = messages[j];
      var email = {
        body: message.getPlainBody()
      };
      
      Logger.log(`Checking email: ${message.getSubject()}`);
      var isGenAI = isGenAIEmail(email);
      Logger.log(`Result: ${isGenAI}`);
      
      if (isGenAI) {
        message.markImportant();
        Logger.log(`Marked as important: ${message.getSubject()}`);
      }
    }
  }
}
```

## Cost Estimation

### GPT-3.5-turbo Pricing (as of 2024)
- Input: ~$0.50 per 1M tokens
- Output: ~$1.50 per 1M tokens

### Estimated Monthly Cost
- 10 emails checked every 5 minutes = 2,880 checks/day
- Average email: ~500 tokens
- Daily cost: ~$0.72
- Monthly cost: ~$22

**Note**: Actual costs may vary based on email length and API pricing changes.

## Security Considerations

1. **API Key Protection**: Use Properties Service instead of hardcoding
2. **Permissions**: Script only requests Gmail read/write permissions
3. **Data Privacy**: Email content is sent to OpenAI; review their privacy policy
4. **Error Handling**: Add try-catch blocks for production use

## Next Steps

1. **Expand Topics**: Add support for multiple topics
2. **Slack Integration**: Send notifications to Slack instead of Gmail
3. **Learning System**: Track false positives/negatives to improve prompts
4. **Multi-language Support**: Handle emails in different languages
5. **Urgency Detection**: Add urgency scoring beyond topic relevance
