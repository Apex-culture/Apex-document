# REQ_15 -- Continue Chat and Save Itinerary

## 1. Requirement Overview

  Field              Description
  ------------------ -------------------------------------------------
  Requirement ID     REQ_15
  Module             AI Trip Planner (Chatbot)
  Requirement Name   Continue Conversation and Save Travel Itinerary
  Priority           Should
  Primary Actor      Member / User

### 1.1 User Story

As a user, I want to adjust an itinerary by continuing the conversation
with the AI and save the itinerary to my personal account so that I can
review and use it during my actual trip.

### 1.2 Business Context

After the AI generates an initial craft village itinerary (REQ_14),
users may want to change destinations, duration, budget, or activities.
They should be able to describe these changes in the same conversation
instead of starting over.

When users are satisfied with an itinerary, they can save it to their
account and access it later from their personal page.

### 1.3 Business Objectives

-   Allow users to refine an itinerary through follow-up messages.
-   Preserve enough conversation context for the AI to understand
    follow-up requests.
-   Store chat messages under the correct conversation session.
-   Allow users to save useful itineraries to their personal accounts.
-   Allow users to view and delete their saved itineraries.
-   Protect users' conversation and itinerary data from unauthorized
    access.

## 2. Scope

This requirement covers:

1.  Continuing an existing AI Trip Planner conversation.
2.  Saving user and AI messages under a chat session.
3.  Retrieving recent conversation context for the AI.
4.  Generating an updated itinerary based on a follow-up request.
5.  Saving a valid itinerary to the user's account.
6.  Listing saved itineraries.
7.  Viewing saved itinerary details.
8.  Deleting a saved itinerary.

Initial itinerary generation is covered by REQ_14.

## 3. Continue Conversation

### 3.1 Functional Description

After receiving an itinerary, the user can send additional messages to
modify or refine it.

Example follow-up requests:

-   "Remove the second craft village from the itinerary."
-   "Change the trip duration to two days."
-   "Reduce the budget to VND 800,000."
-   "Can you add another craft village near this location?"
-   "I want to spend more time on the pottery-making experience."

The chatbot must use the available conversation context, including the
current itinerary, to understand what the user wants to change.

### 3.2 Functional Workflow

#### Step 1 -- Submit a Follow-up Message

1.  The user enters a follow-up request in the existing chat session.
2.  The frontend sends the message and session identifier to the
    backend.
3.  The frontend displays the user's message.
4.  The interface displays a typing or loading indicator while the
    request is processed.

#### Step 2 -- Save the New Message

-   The backend validates the message and session.
-   The backend stores the user's message under the correct chat
    session.
-   The message is assigned the appropriate sender role, such as `user`.

#### Step 3 -- Retrieve Conversation Context

-   The backend retrieves approximately the 3--5 most recent messages
    from the same chat session, as specified in the original
    requirement.
-   The context should include the current itinerary or the latest
    itinerary state when necessary for accurate modification.
-   The backend sends the recent conversation context and new user
    request to the AI service.

The exact context strategy should be agreed upon by the team. If the
current itinerary is not included in the recent messages, it must be
provided separately so the AI can modify the correct itinerary.

#### Step 4 -- Generate the Updated Itinerary

1.  The AI interprets the user's follow-up request.
2.  The AI generates an updated itinerary.
3.  The backend validates the response and any referenced craft village
    records.
4.  The backend returns the response to the frontend.
5.  The frontend displays the updated itinerary in the same
    conversation.

#### Step 5 -- Save the AI Response

-   The backend stores the AI response under the same chat session.
-   The message is assigned the appropriate sender role, such as
    `assistant`.
-   The conversation history is updated so that subsequent messages can
    use the new context.

## 4. Save Itinerary

### 4.1 Functional Description

After the AI returns a valid itinerary, the chatbot displays a **"Save
This Itinerary"** button below the relevant AI response.

When the user selects the button, the system saves the itinerary and
associates it with the authenticated user's account.

### 4.2 Save Workflow

#### Step 1 -- Display the Save Button

-   Display the save button only when the AI response contains a valid
    itinerary.
-   The button should be associated with the specific itinerary version
    returned in that response.

#### Step 2 -- User Selects Save

When the user selects the save button:

1.  The frontend sends the itinerary data or a trusted itinerary
    reference to the backend.
2.  The backend verifies the user's authentication status.
3.  The backend validates the itinerary and its associated data.
4.  The backend saves the itinerary in the database.
5.  The saved record is associated with the authenticated user.
6.  The backend returns the save result.

#### Step 3 -- Display the Result

If saving succeeds:

-   Display a success message such as "Itinerary saved successfully."
-   Update the button state to indicate that the itinerary has been
    saved.
-   Prevent accidental duplicate saves of the same itinerary version,
    according to the agreed product behavior.

If saving fails:

-   Display an error message.
-   Allow the user to retry.
-   Do not show a success state unless the backend confirms that the
    save operation succeeded.

## 5. My Itineraries -- Personal Itinerary Management

Users can open the **"My Itineraries"** section on their personal page
to manage their saved itineraries.

### 5.1 View Saved Itineraries

The system displays a list of itineraries saved by the authenticated
user.

Each item should display available information such as:

-   Itinerary title.
-   Number of travel days.
-   Planned travel date, if provided.
-   Date the itinerary was saved.
-   A control to view details.
-   A control to delete the itinerary.

If the user has not saved any itineraries, display an appropriate empty
state.

### 5.2 View Itinerary Details

When the user selects a saved itinerary:

-   Display the itinerary title.
-   Display activities grouped by day and time slot.
-   Display craft village names and available location information.
-   Display activity descriptions.
-   Display estimated costs when available.
-   Provide links to the corresponding craft village detail pages.

The saved itinerary should reflect the version that the user selected to
save. Later chat changes should not silently modify an already saved
snapshot unless the product explicitly supports synchronized updates.

### 5.3 Delete a Saved Itinerary

-   The user can select the delete action for an itinerary they own.
-   The system displays a confirmation dialog before deletion.
-   If the user confirms, the backend verifies ownership and deletes the
    saved itinerary according to the project's data-retention policy.
-   The frontend refreshes the list and displays the result.
-   If deletion fails, display an error and keep the item visible.

## 6. Data Requirements

The following entities and fields are proposed for this functionality.
They must be compared with the existing database schema before
implementation.

### 6.1 ChatSession

Stores information about a conversation session.

  Field        Description
  ------------ ----------------------------------------------------------
  id           Unique session identifier
  user_id      Owner of the session, if sessions require authentication
  title        Optional conversation title
  created_at   Session creation timestamp
  updated_at   Last update timestamp

### 6.2 ChatMessage

Stores messages sent by the user and AI.

  Field        Description
  ------------ -----------------------------------------------
  id           Unique message identifier
  session_id   Related chat session
  role         Message sender, such as `user` or `assistant`
  content      Message content
  created_at   Message creation timestamp

### 6.3 SavedItinerary

Stores itinerary snapshots saved by users.

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  id                                  Unique saved itinerary identifier

  user_id                             Owner of the saved itinerary

  session_id                          Related chat session, if applicable

  title                               Itinerary title

  itinerary_data                      Structured itinerary content,
                                      potentially stored as JSON

  created_at                          Save timestamp
  -----------------------------------------------------------------------

### 6.4 Data Relationship

A proposed relationship is:

``` text
User
  |
  | 1-to-many
  v
ChatSession
  |
  | 1-to-many
  v
ChatMessage

User
  |
  | 1-to-many
  v
SavedItinerary

ChatSession
  |
  | 1-to-many (optional relationship)
  v
SavedItinerary
```

A chat session may contain multiple messages. A user may save multiple
itinerary versions or itineraries. The exact relationship and uniqueness
constraints must be confirmed with the existing schema and product
decisions.

## 7. Business Rules

  -----------------------------------------------------------------------
  Rule ID                             Business Rule
  ----------------------------------- -----------------------------------
  BR_15_01                            Each chat message must be stored
                                      under the correct chat session.

  BR_15_02                            The backend should retrieve
                                      approximately the 3--5 most recent
                                      messages from the same session as
                                      conversation context, as specified
                                      in the requirement.

  BR_15_03                            The AI must use the follow-up
                                      request and relevant existing
                                      itinerary context when generating
                                      an updated itinerary.

  BR_15_04                            Only a valid itinerary response
                                      should display the save action.

  BR_15_05                            A saved itinerary must be
                                      associated with the authenticated
                                      user who saved it.

  BR_15_06                            Users may view only chat history
                                      and saved itineraries they are
                                      authorized to access.

  BR_15_07                            Users may delete only saved
                                      itineraries they own.

  BR_15_08                            The system must communicate the
                                      result of save and delete
                                      operations.

  BR_15_09                            A failed itinerary update must not
                                      replace the last valid itinerary
                                      with invalid or incomplete data.

  BR_15_10                            A saved itinerary should preserve
                                      the selected itinerary version as a
                                      snapshot unless synchronized
                                      updates are explicitly required.
  -----------------------------------------------------------------------

## 8. Alternative and Exception Flows

  -----------------------------------------------------------------------
  Scenario                            Expected System Behavior
  ----------------------------------- -----------------------------------
  The user is not authenticated and   Ask the user to sign in before
  tries to save an itinerary          saving.

  The user submits an empty follow-up Do not send the message.
  message                             

  The chat session cannot be found    Inform the user that the
                                      conversation is unavailable and
                                      provide an appropriate way to start
                                      a new session.

  The AI cannot generate an updated   Display an error and keep the
  itinerary                           previous valid itinerary available.

  The user selects Save multiple      Prevent unintended duplicate
  times                               records or clearly define whether
                                      separate copies are allowed.

  Saving the itinerary fails          Display an error and allow the user
                                      to retry.

  The user opens another user's       Reject the request without exposing
  itinerary                           the other user's data.

  The user attempts to delete another Reject the request.
  user's itinerary                    

  The user cancels the delete         Keep the itinerary unchanged.
  confirmation                        

  Deletion fails                      Display an error and retain the
                                      item in the list.

  The AI response does not contain a  Do not display the save action.
  valid itinerary                     
  -----------------------------------------------------------------------

## 9. UI/UX Requirements

### 9.1 Chat Conversation

  -----------------------------------------------------------------------
  Component                           Description
  ----------------------------------- -----------------------------------
  Message List                        Displays messages in chronological
                                      order.

  Message Input                       Allows the user to enter follow-up
                                      requests.

  Send Button                         Sends the follow-up message.

  Typing Indicator                    Indicates that the AI is processing
                                      the request.

  Updated Itinerary                   Displays the latest itinerary
                                      returned by the AI.

  Save This Itinerary Button          Saves the itinerary version
                                      associated with the AI response.

  Save Status                         Shows whether the itinerary was
                                      saved successfully or whether
                                      saving failed.
  -----------------------------------------------------------------------
