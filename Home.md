# SOLVIT: EPICs & User Stories

## 1. User Registration, Authentication, Profile Management, Service Request Creation, Search, and Provider Matching

### Epic Description:
Implement the user registration and authentication system, allowing users (service seekers and providers) to create accounts, log in, and manage profiles. This includes role selection (service seeker or provider) and profile customization to suit individual needs. Enable users to post service requests and search for available providers through a list or map view, enhanced by filters based on location, ratings, reviews, and price. Offline support will allow users to draft requests and make profile edits, with syncing once reconnected.

### User Stories:

#### User Sign-In and Log-In
- **User Story**: As a new user, I want to create an account and log in so that I can access my profile, ongoing service requests, and use the app’s services as a service seeker or provider.
  
- **Acceptance Criteria**:
  - Users can register using email or social login (Google, Facebook).
  - Users select their role (service seeker or provider).
  - Validation errors are shown for incorrect inputs (e.g., invalid email).
  - Users can log in via email, Google, or Facebook.
  - The app remembers login credentials for future sessions.
  - Login works offline with cached session data, syncing once reconnected.

#### Profile Management
- **User Story**: As a user, I want to view and edit my profile so that I can update my personal information and service preferences.
  
- **Acceptance Criteria**:
  - Users can edit personal details (e.g., name, contact, role).
  - Changes made offline are synced when the user reconnects.
  - Users receive a confirmation upon successful updates.

#### Create Service Request
- **User Story**: As a service seeker, I want to post a service request so that I can find professionals to resolve my problem.
  
- **Acceptance Criteria**:
  - Users can describe their issue, add photos, and set a location.
  - Service requests can be saved offline and submitted later when online.
  - Confirmation is shown once the request is submitted.

#### Search for Service Providers
- **User Story**: As a service seeker, I want to search for available providers so that I can compare and choose the best professional for my needs.
  
- **Acceptance Criteria**:
  - Users can enter a specific problem in a search bar, displaying professionals who match the problem description.
  - Users can filter by proximity, ratings, response time, availability, and price.
  - Filters work with cached data when offline.
  - Users can activate an emergency mode to quickly find nearby pros, even at a higher cost, for immediate assistance.
  - A list and map view are available for browsing providers.
  - Search works offline using cached data from previous sessions.

---

## 2. Create a fully integrated work environment for the providers.

### Epic Description:
Create a fully integrated work environment for service providers to manage their schedules, optimize their itineraries, predict income, and propose service packages to maximize efficiency and earnings.

### User Stories:

#### Availability Schedule
- **User Story**: As a provider, I want an automated schedule that updates based on my bookings so I can manage my time efficiently.
  
- **Acceptance Criteria**:
  - Providers can access an automated schedule based on their bookings.
  - Providers can add, edit, and delete available time slots.

#### Itinerary Forecasts
- **User Story**: As a provider, I want real-time directions to each client’s location so that I can gain time.
  
- **Acceptance Criteria**:
  - A link redirects providers directly to Waze or Google Maps with the service seeker’s address.

#### Geographic Optimization
- **User Story**: As a provider, I want to optimize my travel routes by clustering appointments geographically so that I can maximize the number of jobs completed in a day.
  
- **Acceptance Criteria**:
  - Bookings are scheduled based on time consumption or location.

#### Income Prediction
- **User Story**: As a provider, I want to predict my income based on my workload so that I can estimate potential earnings.
  
- **Acceptance Criteria**:
  - Providers can input scheduled jobs, including task numbers, durations, and expected payments.
  - The system retrieves workload data from current or planned jobs.

#### New Jobs Notifications
- **User Story**: As a provider, I want smart notifications about customer preferences or special requests to prepare for jobs in advance.
  
- **Acceptance Criteria**:
  - Notifications with job-specific details are delivered as soon as a booking is confirmed.

#### Package Proposals
- **User Story**: As a provider, I want to propose packages with varying prices to clients, saving time when they contact me.
  
- **Acceptance Criteria**:
  - Providers can propose and display different packages with varying prices on their profile.

---

## 3. Communication and Interaction (Chat, Reviews, and Notifications)

### Epic Description:
Enable in-app communication between users and providers with real-time chat and a transparent rating/review system. Set up notifications for request updates, messages, and other events. Offline support ensures access to cached provider profiles, ratings, and past searches, with syncing once reconnected.

### User Stories:

#### In-App Chat
- **User Story**: As a user, I want to chat with providers or service seekers so that I can discuss details about the service request.
  
- **Acceptance Criteria**:
  - Real-time messaging between service seekers and providers.
  - Service seekers/providers can upload images of problems or completed work in the chat.
  - Chat history is cached and available offline.
  - New messages sync once a connection is restored.

#### Dynamic Pricing
- **User Story**: As a provider, I want a dynamic pricing feature to adjust costs if additional tasks are requested during the service.
  
- **Acceptance Criteria**:
  - Providers can update pricing in the app, which users can accept or reject before finalizing payment.

#### Post-Job Reviews and Ratings
- **User Story**: As a service seeker, I want to leave a review and rating after a job is done so that I can help others choose the best provider.
  
- **Acceptance Criteria**:
  - Users receive images of the completed work in the chat and a notification to approve or request revisions.
  - Upon approval, the system registers the work and frees the provider’s schedule.
  - Users can leave a rating (1-5 stars) and written feedback.
  - Offline reviews are saved locally and submitted once reconnected.
  - Providers can respond to reviews, with changes syncing when online.

#### Notifications for Service Updates
- **User Story**: As a user, I want to receive notifications about service updates to stay informed of any changes or actions needed.
  
- **Acceptance Criteria**:
  - Users receive push notifications for messages, request updates, and confirmations.
  - Local notifications continue working offline, syncing when connected.
  - Notifications are customizable in user settings.

---

## 4. AI Features & More

### Epic Description:
Integrate AI functionality and other advanced features to improve user experience, such as provider recommendations, problem classification from images, and in-app gamification for service providers.

### User Stories:

#### AI-Driven Provider Recommendations
- **User Story**: As a service seeker, I want AI recommendations for the best provider based on my issue description or photos so that I can make a quick decision.
  
- **Acceptance Criteria**:
  - AI suggests top providers based on issue descriptions, uploaded images, and past service history.
  - AI works offline by caching previous recommendation data and updates when reconnected.

#### AI-Powered Problem Classification
- **User Story**: As a service seeker, I want the app to classify my problem from a photo so that I can get provider recommendations quickly.
  
- **Acceptance Criteria**:
  - AI scans uploaded images, categorizes the issue, and suggests professionals.
  - Classification works offline with cached models, updating when connected.
  - Users are notified when the AI result is available, even offline.

#### In-App Gamification
- **User Story**: As a provider, I want to earn rewards like better search rankings for high ratings so that I’m more motivated in my work.
  
- **Acceptance Criteria**:
  - Providers with an average rating of 4.5 stars or higher receive a badge, improving their search ranking.
  - Providers can track rewards progress (e.g., job completion milestones, rating achievements).
  - Notifications are sent when milestones are reached, boosting search visibility as a reward.

#### In-App Payment
- **User Story**: As a user, I want to make secure payments through the app and use escrow to ensure the provider fulfills their obligations.
  
- **Acceptance Criteria**:
  - Users can add multiple payment methods (e.g., credit card, PayPal) and securely store them.
  - Upon service completion, users can make one-click payments.
  - Payment confirmations and receipts are provided to users and providers, with real-time updates on payment status.
