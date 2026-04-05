"""
=============================================================
  BRIGHT SMILE DENTAL CLINIC — FAQ Chatbot
=============================================================
  Compatible with: VS Code  |  Google Colab
  Python version : 3.7+
  Dependencies   : None (uses only the built-in 're' module)
=============================================================

HOW IT WORKS
------------
The bot uses keyword-matching with Python's 're' (regular expressions)
module to detect what the user is asking about, then returns a
pre-written polite response. 
INTENTS HANDLED (7 total)
--------------------------
  1. Greeting          - hi, hello, hey ...
  2. Services          - what services, cleaning, braces, whitening ...
  3. Appointments      - book, schedule, cancel, reschedule ...
  4. Billing / Cost    - price, cost, insurance, payment ...
  5. Hours / Location  - hours, open, where, address ...
  6. Emergency         - emergency, pain, toothache, urgent ...
  7. Goodbye           - bye, thank you, see you ...
"""

# ------------------------------------------------------------------ #
# 1. IMPORT                                                           #
# ------------------------------------------------------------------ #
# 're' is Python's built-in regular-expression library.              #
# It lets us search for patterns inside strings without installing    #
# anything extra -- works straight away in VS Code and Google Colab. #
# ------------------------------------------------------------------ #
import re


# ------------------------------------------------------------------ #
# 2. RESPONSE LIBRARY                                                 #
# ------------------------------------------------------------------ #
# A Python DICTIONARY that maps an "intent label" (a short name we   #
# chose) to the full text the bot will print.                        #
#                                                                     #
# Why a dictionary?                                                   #
#  - Easy to read and update.                                        #
#  - O(1) lookup -- instantly retrieve a response by its key.       #
# ------------------------------------------------------------------ #

RESPONSES = {

    # ---- Intent 1: GREETING ----------------------------------------
    "greeting": (
        "Hello! Welcome to Bright Smile Dental Clinic.\n"
        "I'm your virtual assistant. I can help you with:\n"
        "  * Our dental services\n"
        "  * Booking or changing appointments\n"
        "  * Billing and insurance questions\n"
        "  * Clinic hours and location\n"
        "  * Dental emergencies\n\n"
        "Just type your question and I'll do my best to help!"
    ),

    # ---- Intent 2: SERVICES ----------------------------------------
    "services": (
        "At Bright Smile Dental Clinic we offer a wide range of services:\n\n"
        "  GENERAL DENTISTRY\n"
        "  - Routine check-ups & professional cleaning\n"
        "  - Cavity fillings (tooth-coloured composite)\n"
        "  - Root canal treatment\n"
        "  - Tooth extractions\n\n"
        "  COSMETIC DENTISTRY\n"
        "  - Teeth whitening (in-clinic & take-home kits)\n"
        "  - Dental veneers & bonding\n\n"
        "  ORTHODONTICS\n"
        "  - Traditional metal braces\n"
        "  - Clear aligners (e.g. Invisalign)\n\n"
        "  RESTORATIVE\n"
        "  - Dental implants, crowns & bridges\n"
        "  - Dentures (full & partial)\n\n"
        "Would you like details on any specific service?"
    ),

    # ---- Intent 3: APPOINTMENT -------------------------------------
    "appointment": (
        "Booking or managing your appointment is easy!\n\n"
        "  BOOK  --> Call us : +254 700 123 456\n"
        "           Email    : appointments@brightsmile.co.ke\n"
        "           Website  : www.brightsmile.co.ke\n\n"
        "  CANCEL / RESCHEDULE\n"
        "  Please give us at least 24 hours notice so we can\n"
        "  offer your slot to another patient.\n\n"
        "  REMINDERS\n"
        "  We send an SMS reminder 24 hours before your visit.\n\n"
        "Is there anything else I can help you with?"
    ),

    # ---- Intent 4: BILLING -----------------------------------------
    "billing": (
        "Billing, Pricing & Insurance:\n\n"
        "  PAYMENT METHODS\n"
        "  We accept cash, M-Pesa, Visa, and Mastercard.\n\n"
        "  INSURANCE\n"
        "  We are registered with Jubilee, AAR, Madison,\n"
        "  UAP, APA, and Britam. Bring your insurance card.\n\n"
        "  APPROXIMATE PRICE GUIDE (KES)\n"
        "  Consultation          : from 1,000\n"
        "  Cleaning (scaling)    : from 3,500\n"
        "  Tooth-coloured filling: from 5,000\n"
        "  Tooth extraction      : from 3,000\n"
        "  Root canal            : from 15,000\n"
        "  Teeth whitening       : from 12,000\n"
        "  Dental implant        : from 80,000\n\n"
        "  * Prices are estimates. A personalised quote is given\n"
        "    after your initial consultation.\n\n"
        "Any other questions?"
    ),

    # ---- Intent 5: HOURS & LOCATION --------------------------------
    "hours_location": (
        "Clinic Hours & Location:\n\n"
        "  ADDRESS\n"
        "  Bright Smile Dental Clinic\n"
        "  3rd Floor, Westlands Square, Nairobi, Kenya\n\n"
        "  OPENING HOURS\n"
        "  Monday - Friday : 8:00 AM - 6:00 PM\n"
        "  Saturday        : 9:00 AM - 4:00 PM\n"
        "  Sunday          : Closed\n\n"
        "  Phone : +254 700 123 456\n"
        "  Email : info@brightsmile.co.ke\n\n"
        "Need directions? Google Maps: bit.ly/BrightSmileNBI"
    ),

    # ---- Intent 6: EMERGENCY ---------------------------------------
    "emergency": (
        "DENTAL EMERGENCY? We are here to help!\n\n"
        "  CALL US IMMEDIATELY: +254 700 123 456\n"
        "  We reserve daily emergency slots for urgent cases.\n\n"
        "  COMMON EMERGENCIES WE TREAT\n"
        "  - Severe toothache or throbbing pain\n"
        "  - Knocked-out or broken tooth\n"
        "  - Lost filling or crown\n"
        "  - Swollen jaw or facial swelling\n"
        "  - Bleeding gums that won't stop\n\n"
        "  QUICK TIP WHILE YOU WAIT\n"
        "  - Knocked-out tooth? Keep it moist in milk or saliva.\n"
        "  - Swelling? Apply a cold pack (not heat) to your cheek.\n"
        "  - Avoid placing aspirin directly on gum tissue.\n\n"
        "Please don't delay -- call us right away!"
    ),

    # ---- Intent 7: GOODBYE -----------------------------------------
    "goodbye": (
        "Thank you for chatting with Bright Smile Dental Clinic!\n"
        "We look forward to seeing you soon.\n"
        "Have a wonderful, cavity-free day!"
    ),

    # ---- Catch-all: FALLBACK ---------------------------------------
    "fallback": (
        "I'm sorry, I didn't quite understand that.\n"
        "I can help you with:\n"
        "  1 - Our dental services\n"
        "  2 - Booking / changing appointments\n"
        "  3 - Billing and insurance\n"
        "  4 - Clinic hours and location\n"
        "  5 - Dental emergencies\n\n"
        "Please try rephrasing, or type a number (1-5) above."
    ),
}


# ------------------------------------------------------------------ #
# 3. INTENT-DETECTION PATTERNS                                        #
# ------------------------------------------------------------------ #
# A Python LIST of tuples.  Each tuple holds:                        #
#   ( "intent_label",  compiled_regex_pattern )                      #
#                                                                     #
# re.compile(pattern, flags)                                         #
#   Converts a pattern string into a regex object.                   #
#   Compiling once here is faster than re.search(pattern, text)      #
#   inside the loop, because the pattern isn't re-compiled each time.#
#                                                                     #
# re.IGNORECASE                                                       #
#   Makes the match case-insensitive: "Hello" matches "hello".       #
#                                                                     #
# Regex syntax used:                                                  #
#   \b   = word boundary (prevents partial-word matches)             #
#   |    = OR operator  (word1|word2|word3)                         #
#   ( )  = grouping                                                  #
# ------------------------------------------------------------------ #

INTENT_PATTERNS = [

    # ---- 1. GREETING -----------------------------------------------
    # Matches typical first words a user might type when starting chat.
    ("greeting",
     re.compile(
         r"\b(hi|hello|hey|good morning|good afternoon|good evening|"
         r"howdy|greetings|start|begin|help)\b",
         re.IGNORECASE
     )),

    # ---- 2. BILLING ------------------------------------------------
    # Matches money, payment, and insurance-related words.
    # Placed BEFORE services so "how much does a cleaning cost?" hits
    # billing (the user wants a price) rather than services.
    ("billing",
     re.compile(
         r"\b(bill|billing|cost|costs|price|prices|pricing|fee|fees|"
         r"charge|charges|payment|payments|pay|insurance|cover|"
         r"covered|how much|affordable|cheap|expensive|"
         r"m-pesa|mpesa|visa|mastercard|card)\b",
         re.IGNORECASE
     )),

    # ---- 3. SERVICES -----------------------------------------------
    # Matches words related to dental procedures and treatments.
    ("services",
     re.compile(
         r"\b(service|services|offer|treatment|treatments|cleaning|"
         r"whitening|brace|braces|filling|fillings|implant|implants|"
         r"crown|crowns|root canal|extraction|veneer|veneers|"
         r"aligner|aligners|invisalign|denture|dentures|cosmetic|"
         r"what do you do|what can you treat|general dentist)\b",
         re.IGNORECASE
     )),

    # ---- 4. APPOINTMENT --------------------------------------------
    # Matches booking, scheduling, and calendar-related words.
    ("appointment",
     re.compile(
         r"\b(appointment|appointments|book|booking|schedule|"
         r"reschedule|cancel|cancellation|slot|visit|"
         r"see a dentist|make an appointment|"
         r"change my appointment|available)\b",
         re.IGNORECASE
     )),

    # ---- 5. HOURS & LOCATION ---------------------------------------
    # Matches queries about when the clinic is open or where it is.
    ("hours_location",
     re.compile(
         r"\b(hour|hours|open|opening|close|closing|location|address|"
         r"where|directions|map|find you|find the clinic|"
         r"working hours|office hours|when|contact)\b",
         re.IGNORECASE
     )),

    # ---- 6. EMERGENCY ----------------------------------------------
    # Matches urgent or pain-related words.
    ("emergency",
     re.compile(
         r"\b(emergency|emergencies|urgent|pain|painful|ache|toothache|"
         r"broken tooth|knocked|swollen|swelling|bleeding|"
         r"lost crown|lost filling|abscess|cracked|severe|"
         r"hurts|hurting|it hurts|my tooth)\b",
         re.IGNORECASE
     )),

    # ---- 7. GOODBYE ------------------------------------------------
    # Matches farewell and thank-you phrases.
    ("goodbye",
     re.compile(
         r"\b(bye|goodbye|good bye|see you|see ya|farewell|"
         r"thank you|thanks|cheers|take care|have a good|"
         r"exit|quit)\b",
         re.IGNORECASE
     )),
]


# ------------------------------------------------------------------ #
# 4. CORE FUNCTION: get_response()                                    #
# ------------------------------------------------------------------ #
# Takes whatever the user typed (a string) and returns the bot reply. #
#                                                                     #
# ALGORITHM:                                                          #
#   a) Strip extra whitespace from the input.                        #
#   b) If the input is empty, ask the user to type something.       #
#   c) Loop through every (label, pattern) in INTENT_PATTERNS.      #
#      - re.search() scans the WHOLE string for the pattern.        #
#        (Unlike re.match() which only checks the very start.)      #
#      - If a match is found, immediately return that response.     #
#   d) If the loop finishes without any match, return fallback.     #
# ------------------------------------------------------------------ #

def get_response(user_input):
    """
    Detect the user's intent via keyword matching and return a response.

    Parameters
    ----------
    user_input : str
        Text typed by the user.

    Returns
    -------
    str
        The bot's reply string.
    """

    # a) Remove leading and trailing whitespace characters (spaces, tabs)
    user_input = user_input.strip()

    # b) Guard against empty input -- the user just pressed Enter
    if not user_input:
        return "Please type a question so I can help you!"

    # c) Check each intent pattern in the order they appear in the list.
    #    Order matters: more specific intents should come before general ones.
    for intent_label, pattern in INTENT_PATTERNS:

        # re.search(pattern, string) returns a Match object if the
        # pattern exists ANYWHERE inside 'user_input', or None if not.
        if pattern.search(user_input):

            # Match found!
            # Use the intent_label as a key to retrieve the response text.
            return RESPONSES[intent_label]

    # d) No pattern matched -- return the catch-all fallback message.
    return RESPONSES["fallback"]


# ------------------------------------------------------------------ #
# 5. NUMBER-SHORTCUT HANDLER                                          #
# ------------------------------------------------------------------ #
# The fallback response shows numbered options (1-5).                #
# This function lets the user type just "1", "2", etc.              #
# Returns None if the input is not a recognised shortcut.           #
# ------------------------------------------------------------------ #

# Dictionary mapping a digit string to an intent label
NUMBER_MAP = {
    "1": "services",
    "2": "appointment",
    "3": "billing",
    "4": "hours_location",
    "5": "emergency",
}


def handle_number_shortcut(user_input):
    """
    Return a response if the user typed a single-digit shortcut (1-5).
    Returns None if the input is not a shortcut.
    """

    # .strip() removes accidental spaces so "  2  " still works
    stripped = user_input.strip()

    # Check whether the stripped input is one of our keys ("1".."5")
    if stripped in NUMBER_MAP:
        intent = NUMBER_MAP[stripped]   # e.g. "billing"
        return RESPONSES[intent]        # Return that intent's full response

    return None     # Not a shortcut -- caller should do full matching


# ------------------------------------------------------------------ #
# 6. MAIN CHAT LOOP                                                   #
# ------------------------------------------------------------------ #
# run_chatbot() is the interactive entry point.                       #
# It:                                                                 #
#   - Prints a welcome banner                                        #
#   - Shows the greeting message automatically                       #
#   - Loops: reads user input --> gets response --> prints reply     #
#   - Exits when the user says goodbye, types quit, or presses Ctrl+C#
# ------------------------------------------------------------------ #

def run_chatbot():
    """
    Start the interactive terminal-based chatbot session.
    Works in VS Code terminal and Google Colab.
    """

    # --- Print a decorative banner at startup ---
    print("\n" + "=" * 60)
    print("   BRIGHT SMILE DENTAL CLINIC -- Virtual Assistant")
    print("=" * 60)
    print("   Type your question below. Type 'quit' to exit.\n")

    # --- Show the greeting message automatically at session start ---
    # This gives the user context without them having to say hello first.
    print("Bot:", RESPONSES["greeting"])
    print()   # Blank line for visual breathing room

    # --- Infinite conversation loop ---
    # We use 'while True' because we don't know in advance how many
    # messages the user will send.  We break out manually when done.
    while True:

        # input() prints the prompt "You: " and WAITS for the user
        # to type something and press Enter.
        # The try-except handles Ctrl+C (KeyboardInterrupt) so the
        # program exits cleanly instead of showing a scary traceback.
        try:
            user_input = input("You: ")
        except (KeyboardInterrupt, EOFError):
            # EOFError can occur in some Colab environments
            print("\nBot:", RESPONSES["goodbye"])
            break   # Exit the while loop

        # Allow hard-coded exit commands regardless of pattern matching.
        # .lower() makes the check case-insensitive ("QUIT" == "quit").
        if user_input.strip().lower() in ("quit", "exit"):
            print("Bot:", RESPONSES["goodbye"])
            break

        # ---- Step 1: Check for number shortcuts first ----
        # This is the fastest path -- no regex needed for a single digit.
        shortcut_response = handle_number_shortcut(user_input)

        if shortcut_response:
            # User typed "1", "2", etc. -- use that response directly.
            response = shortcut_response
        else:
            # ---- Step 2: Full keyword-matching logic ----
            response = get_response(user_input)

        # Print the bot's reply.
        # The f-string inserts the response variable into the string.
        print(f"\nBot: {response}\n")

        # If we just printed the goodbye message, end the loop.
        # This prevents the user from typing again after saying bye.
        if response == RESPONSES["goodbye"]:
            break


# ------------------------------------------------------------------ #
# 7. SCRIPT ENTRY POINT                                               #
# ------------------------------------------------------------------ #
# '__name__' is a special Python variable.                           #
# When you run  'python dentist_chatbot.py'  directly,              #
# Python sets __name__ to "__main__", so run_chatbot() is called.   #
#                                                                     #
# When another script imports this file as a module,                #
# __name__ is the module name, NOT "__main__",                      #
# so run_chatbot() is NOT called automatically -- which is correct. #
# ------------------------------------------------------------------ #

if __name__ == "__main__":
    run_chatbot()
