import os
import sys
from google import genai
from google.genai import errors


def run_mock_interview():
  # Ensure API key is present
  if not os.environ.get("GEMINI_API_KEY"):
    print("Error: GEMINI_API_KEY environment variable not set.")
    print("Please set it using: export GEMINI_API_KEY='your_api_key'")
    sys.exit(1)

  # Initialize the client (picks up GEMINI_API_KEY automatically)
  client = genai.Client()

  # Configure the interview role and questions
  role = "Junior Python Developer"
  questions = [
      "Can you explain the difference between a list and a tuple in Python?",
      "What is a decorator in Python and how do you use it?",
      "How does memory management work in Python?",
  ]

  print(f"=== AI Mock Interviewer: {role} ===")
  print("Type your answers below each question. Type 'quit' to exit early.\n")

  # Start a chat session to maintain conversation context
  try:
    chat = client.chats.create(
        model="gemini-2.5-flash",
        config={
            "system_instruction": (
                f"You are a professional technical interviewer for a {role} position."
                " Ask the provided questions one by one. Evaluate the candidate's answer,"
                " provide constructive and concise feedback (score out of 10 and tips), "
                " and then move to the next question."
            )
        },
    )
  except errors.APIError as e:
    print(f"Failed to initialize chat session: {e}")
    return

  # Iterate through interview questions
  for i, question in enumerate(questions, 1):
    print(f"\nQuestion {i}: {question}")
    user_answer = input("\nYour Answer: ").strip()

    if user_answer.lower() == "quit":
      print("\nInterview ended early. Good luck!")
      break

    print("\nInterviewer is reviewing your answer...")

    try:
      # Send user response to the model
      response = chat.send_message(
          f"Question: {question}\nCandidate Answer: {user_answer}"
      )
      print(f"\nFeedback:\n{response.text}")
      print("-" * 50)
    except errors.APIError as e:
      print(f"\nAn error occurred while communicating with Gemini: {e}")

  print("\n=== Interview Finished! Thanks for practicing. ===")


if __name__ == "__main__":
  run_mock_interview()
  
