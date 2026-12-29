# REQ_14 -- AI Trip Planner

## 1. Requirement Overview

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  Requirement ID                      REQ_14

  Module                              AI Trip Planner (Chatbot)

  Requirement Name                    Chat with AI to Generate a Craft
                                      Village Experience Itinerary

  Priority                            Must

  Primary Actor                       Member / User
  -----------------------------------------------------------------------

### 1.1 User Story

As a user, I want to enter my travel needs (such as the craft village or
region I want to visit, number of days, and estimated budget) into an AI
chatbot so that I can receive a practical itinerary based on the craft
village data stored in the system database.

### 1.2 Business Context

The platform helps users discover, learn about, and experience
traditional Vietnamese craft villages. Planning a visit may require
users to collect information from multiple sources, including locations,
opening hours, activities, estimated costs, and possible combinations of
destinations.

The AI Trip Planner provides a conversational interface where users can
describe their needs in natural language. The system retrieves relevant
craft village data from its database and provides that data to an AI
model to generate a suggested itinerary.

### 1.3 Business Objectives

-   Help users plan visits to traditional craft villages more easily.
-   Personalize suggested itineraries according to users' destinations,
    available time, budget, and interests.
-   Use craft village information already stored in the system.
-   Reduce the time users spend searching for and organizing travel
    information.
-   Provide practical itinerary suggestions with links to relevant craft
    village detail pages.

## 2. Scope

This requirement covers:

1.  Accessing the AI Trip Planner from the main interface.
2.  Opening the chatbot from a craft village detail page.
3.  Sending a natural-language itinerary request.
4.  Extracting relevant travel requirements from the user's message.
5.  Retrieving matching craft village records from the database.
6.  Sending the user request and retrieved data to an AI model or Mock
    AI API.
7.  Displaying the generated itinerary.
8.  Handling missing data and service errors.

Conversation history management and saving itineraries are covered
separately by REQ_15.

## 3. Entry Points

### 3.1 Main Interface

-   Display an AI Trip Planner chatbot icon or entry point on the main
    interface.
-   When the user selects it, open the chatbot interface.
-   The user can start a new itinerary request without selecting a
    specific craft village first.

### 3.2 Craft Village Detail Page

-   Display a button labelled **"Plan a Trip Here"** (or the approved
    Vietnamese equivalent, such as "Lập plan đi nơi này") on a craft
    village detail page.
-   When selected, open the chatbot.
-   Pass the current craft village ID or other trusted context to the
    chatbot so that the current village can be used as the initial
    destination context.
-   The user can still add or change destinations in the conversation.

## 4. Input Requirements

Users can enter their needs in natural language. They are not required
to provide every field in one message.

  -----------------------------------------------------------------------
  Input                   Description             Example
  ----------------------- ----------------------- -----------------------
  Destination             A specific craft        Thanh Ha Pottery
                          village the user wants  Village
                          to visit                

  Region                  A region or province    Central Vietnam
                          the user wants to       
                          explore                 

  Duration                Expected trip duration  2 days

  Budget                  Estimated total or      VND 1,500,000
                          per-person budget;      
                          clarify the             
                          interpretation where    
                          needed                  

  Preferences             Interests or preferred  Pottery making,
                          experiences             cultural learning

  Travel date/time        Planned travel date or  This weekend
                          period                  
  -----------------------------------------------------------------------

### 4.1 Example Prompts

-   "Plan a one-day trip to Thanh Ha Pottery Village."
-   "Suggest two craft villages in Central Vietnam for a weekend trip."
-   "I have a budget of VND 1,000,000 and want to visit traditional
    craft villages for two days."
-   "I would like to visit a craft village and join a pottery-making
    activity."

## 5. Functional Workflow

### Step 1 -- Submit a Request

1.  The user enters a request in the chatbot message input.
2.  The user selects the Send button.
3.  The frontend displays the user's message.
4.  The interface displays a loading or typing indicator while the
    request is being processed.
5.  The frontend sends the message and any available trusted context
    (for example, a craft village ID) to the backend.

### Step 2 -- Extract User Requirements

The backend processes the message and identifies relevant information,
where available:

-   Craft village name.
-   Region or location.
-   Number of travel days.
-   Estimated budget.
-   Travel date or period.
-   Preferred activities and interests.

If important information is missing or ambiguous, the system may ask a
follow-up question or generate a clearly qualified suggestion using the
information available.

### Step 3 -- Retrieve Craft Village Data

The backend queries the craft village database (the initial requirement
refers to `craft_villages`) using the extracted requirements.

Potential data fields include:

  Data Field           Purpose
  -------------------- ----------------------------------------------
  Village ID           Identify the craft village record
  Village Name         Display the craft village name
  Address / Location   Identify where the village is located
  Opening Hours        Provide available opening-hour information
  Estimated Duration   Indicate the expected visit duration
  Estimated Cost       Provide cost information when available
  Description          Describe the craft village
  Activities           Describe available experiences or activities

The actual fields must be confirmed against the project's current
database schema. The system must not assume that every field exists.

### Step 4 -- Generate the Itinerary with AI

1.  The backend sends the user's request and relevant database records
    to the AI service.
2.  The AI analyzes the user's needs and the supplied craft village
    information.
3.  The AI generates a structured itinerary.
4.  The backend validates the AI response before returning it to the
    frontend.
5.  During development or before production AI integration, a Mock AI
    API may be used to test the workflow.

The AI must base factual craft village information on the data supplied
by the backend. It must not invent craft villages, addresses, opening
hours, activities, or prices.

### Step 5 -- Display the Itinerary

Display the generated itinerary in the chatbot conversation.

The itinerary should include, when supported by database data:

-   Itinerary title.
-   Day-by-day organization.
-   Suggested time slots (for example, Morning, Afternoon, and Evening).
-   Craft village name and location.
-   Suggested activities.
-   Estimated visit duration.
-   Estimated cost.
-   A link to the corresponding craft village detail page.

If a field is unavailable, indicate that the information is not
available rather than inventing a value.

### Step 6 -- Handle No Matching Data

If no suitable craft village records are found:

-   Do not generate a fictional destination.
-   Explain that no matching craft village data was found.
-   Suggest available alternatives from the database, if suitable
    alternatives exist.
-   Allow the user to revise the destination, region, duration, or other
    requirements.

## 6. Business Rules

  -----------------------------------------------------------------------
  Rule ID                             Business Rule
  ----------------------------------- -----------------------------------
  BR_14_01                            The AI may recommend only craft
                                      villages supported by records
                                      retrieved from the system database.

  BR_14_02                            The itinerary must consider the
                                      user's request and the craft
                                      village data supplied by the
                                      backend.

  BR_14_03                            The system must not invent factual
                                      details such as addresses, opening
                                      hours, activities, or costs when
                                      those details are not available in
                                      the database.

  BR_14_04                            If required information is missing
                                      or ambiguous, the chatbot may ask
                                      the user for clarification or
                                      provide a qualified suggestion
                                      based on available information.

  BR_14_05                            The itinerary should be organized
                                      by travel day and suggested time
                                      slot.

  BR_14_06                            If no matching data is found, the
                                      system must clearly communicate
                                      this and must not return a
                                      fabricated itinerary.

  BR_14_07                            Each craft village link in the
                                      itinerary must point to the correct
                                      detail page.

  BR_14_08                            The backend is responsible for
                                      retrieving and validating database
                                      data before it is passed to the AI
                                      service.
  -----------------------------------------------------------------------

## 7. Alternative and Exception Flows

  -----------------------------------------------------------------------
  Scenario                            Expected System Behavior
  ----------------------------------- -----------------------------------
  The user submits an empty message   Do not send the message; keep the
                                      input available.

  The request is too vague            Ask a clarifying question or offer
                                      suggested choices.

  The requested craft village does    Explain that no matching record was
  not exist in the database           found and suggest available
                                      alternatives, if any.

  Cost data is unavailable            Do not invent a price; indicate
                                      that cost information is
                                      unavailable.

  The AI API does not respond         Show a temporary error message and
                                      allow the user to retry.

  The database query fails            Inform the user that craft village
                                      information cannot currently be
                                      retrieved.

  The AI returns an invalid response  Reject or safely handle the invalid
  format                              response; do not display it as a
                                      valid itinerary.

  Some itinerary fields are missing   Display only validated information
                                      and clearly identify unavailable
                                      details.
  -----------------------------------------------------------------------

## 8. UI/UX Requirements

### 8.1 Chatbot Interface

  -----------------------------------------------------------------------
  Component                           Description
  ----------------------------------- -----------------------------------
  Chatbot Entry Icon                  Opens the AI Trip Planner from the
                                      main interface.

  Chat Header                         Displays the AI Trip Planner name
                                      and relevant session information.

  Message List                        Displays user and AI messages.

  Message Input                       Allows the user to enter a
                                      natural-language request.

  Send Button                         Submits the user's message.

  Typing Indicator                    Indicates that the AI is processing
                                      the request.

  Suggested Prompts                   Provides example prompts to help
                                      users get started.
  -----------------------------------------------------------------------

### 8.2 Itinerary Result

  -----------------------------------------------------------------------
  Component                           Description
  ----------------------------------- -----------------------------------
  Itinerary Title                     Displays the suggested trip title.

  Day Section                         Separates the itinerary by day.

  Time Slot                           Groups activities by suggested time
                                      of day.

  Village Information                 Displays the craft village name and
                                      available location information.

  Activities                          Displays suggested experiences
                                      supported by available data.

  Estimated Cost                      Displays cost information when
                                      available.

  Detail Link                         Opens the relevant craft village
                                      detail page.
  -----------------------------------------------------------------------

