# FULL NAME : 
# LYNN NJERI GATHRIRIMU

# REGISTRATION NUMBER : 
# 250908DAI
# 
# ============================================================================


# PROJECT TITLE : 

# BRIGHT SMILE DENTAL CLINIC - FAQ CHATBOT
#
# ============================================================================


# PROJECT DESCRIPTION :

# BRIGHT SMILE DENTAL CLINIC - FAQ Chatbot Compatible with: VS Code, Google Colab. Python version : 3.7+ 
# The bot uses keyword-matching with Python's 're' (regular expressions) module to detect what the user is asking about.
# It then returns a pre-written polite response. 
# Pattern matching and if-elif-else logic are used.
#
# ============================================================================


# PYTHON LIBRARIES USED :

# Only ONE Python Library was used.
# "re" - Python's Built-in Regular Expressions Module
# It is part of Python's Standard Library, it therefore requires no installation. 
# It ships with Python itself.
# It  provides tools necessary for searching, matching, and manipulationg text using Regular Expression Patterns.
#
# HOW IT WAS USED IN THIS PROJECT : 

# 1. Compiling patterns with re.compile()

# "re.compile()" is used throughout the "INTENT_PATTERNS" list to pre-build each keyword pattern into a reusable object.
#   For example: 
    re.compile(r"hi|hello|hey|good morning|good afternoon|greetings", re.IGNORECASE)

# The "re.IGNORECASE" flag makes matching case-insensitive.
#   For example: 
#   "HELLO", "Hello", and "hello" all trigger the SAME intent.

# Compiling once at the start is more efficient than recompiling the pattern on every user message inside the loop 

# 2. Searching for matches with ".search()"

# Inside the "get_response()" function, the complied pattern's ".search()" method is called on each user input:

  if pattern.search(user_input):

# ".search()" scans the entire string for the pattern (unlike .match(), which only checks the start of the string).
# If it finds the keyword anywhere in the user's message, it returns a Match object (truthy); otherwise it returns None (falsy).
# This drives the entire intent-detection logic — whichever pattern matches first determines the bot's response.
#
# ============================================================================


# HOW TO RUN THE CODE :

#  GOOGLE COLAB QUICK-START
#
#  Copy this entire file into a Colab cell, then in a NEW cell try:
#
#  Option A -- Full interactive session:
#      run_chatbot()
#
#  Option B -- Test a single response:
#      print(get_response("How much does a cleaning cost?"))
#
#  Option C -- Batch test all intents:
#      test_inputs = [
#          "Hello!",
#          "What services do you offer?",
#          "I want to book an appointment",
#          "Do you accept insurance?",
#          "What are your opening hours?",
#          "I have a severe toothache, emergency!",
#          "Goodbye and thank you",
#          "xyzzy",          # should trigger fallback
#      ]
#      for msg in test_inputs:
#          print(f"User : {msg}")
#          print(f"Bot  : {get_response(msg)}")
#          print("-" * 50)
# ==================================================================
# ==================================================================
