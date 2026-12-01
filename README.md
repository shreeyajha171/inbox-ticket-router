# Inbox Ticket Router

Turns messy support messages into clean tickets: category, priority and owner.
Messages the AI can't sort are sent to a human instead of guessed.

Track: Automation (idea B1, Messy inbox to routed tickets)

## How it works
1. A message goes to a Gemini model with clear sorting instructions.
2. The model replies with a category, a priority and a one-line reason.
3. The code looks up the owner team from the category, so the AI can't invent one.
4. Empty, unclear or unreadable cases go to "Unsure / Human review".

## Setup
1. Get a free API key at aistudio.google.com.
2. Open colab.research.google.com, choose File > Upload notebook, and upload the notebook from this repo.
3. In Colab, click the key icon (Secrets), add a secret named GEMINI_API_KEY with your key, and turn on Notebook access.
4. Run the cells from top to bottom. The last cell scores the 10 test messages.

## How I measured it
I wrote 10 realistic, made-up messages (English, Hindi and mixed) with the expected category and priority. A test passes only if both match.

- First version of the rules: 8 of 10 (80%). Both misses were priority levels (a double charge and an email change).
- After tightening the priority rules: 9 of 10 (90%). Both misses were fixed, but one test now fails: a forgotten-password message is rated High, and I expected Medium.

Limits: I tuned the rules after seeing the failures, so 90% is likely optimistic on new messages. Results can vary slightly between runs, and priority is partly a judgement call.

## Reliability
- Retries when the model is busy and falls back to other Gemini models.
- Empty messages go straight to human review.
- Unreadable or unexpected AI replies go to human review instead of crashing.
- Owner comes from a fixed table, not from the AI.

All data in this repo is made up. No API keys are stored here.
