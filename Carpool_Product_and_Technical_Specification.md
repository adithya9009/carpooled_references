# Carpool --- Product, UX, Architecture & Implementation Specification

**Document status:** Initial consolidated specification\
**Platform:** Android\
**Backend:** Hybrid local Android data layer + central server\
**Initial demonstration geography:** Chennai, focused region from the
user's second Google Earth measurement\
**Last consolidated:** 5 December 2026

------------------------------------------------------------------------

## 1. Product definition

Carpool is a public, trust-based carpooling platform with intelligent
route and passenger matching.

The product has two central pillars:

1.  **Trust:** Users must be verified before they can access ride
    discovery, publish rides, request seats, or coordinate rides.
2.  **Intelligent matching:** The system compares actual road journeys,
    departure times, pickup/drop-off feasibility, detours, and seat
    availability---not merely whether two users selected the same
    destination.

### Product principles

-   Public registration, subject to eligibility and verification.
-   Driver-led and passenger-led journey discovery.
-   Map and list views for finding compatible journeys.
-   Route-aware matching using road-network travel times.
-   Privacy-conscious profiles and location handling.
-   No advertisements.
-   No AI-generated imagery.
-   Smooth, restrained native Android animations.
-   A portable backend that can run on local hardware, GitHub
    Codespaces, or a cloud VM.

### Safety and eligibility

Independent ride publishing, matching, and coordination should be
restricted to eligible adults. Minors should not independently arrange
rides with strangers. Any future minor-facing mode would need a
guardian-managed, closed-community arrangement and a separate safety
design.

Verification is an eligibility gate, not a score. A user cannot
compensate for missing verification with a high route-compatibility
score.

------------------------------------------------------------------------

## 2. Finalized product decisions

  -----------------------------------------------------------------------
  Area                                Decision
  ----------------------------------- -----------------------------------
  Audience                            Public, with eligibility and
                                      verification controls

  Android platform                    Native Android

  UI framework                        Kotlin + Jetpack Compose

  Local persistence                   Room / SQLite

  Background work                     WorkManager

  Networking                          Retrofit + OkHttp

  Server framework                    Python + FastAPI

  Main database                       PostgreSQL

  Geospatial database features        PostGIS

  Routing engine                      OSRM, initially using MLD

  Matching algorithm                  Custom RouteFit algorithm

  Multi-stop optimization             Google OR-Tools as a later optional
                                      component

  Main UX                             Both driver offers and passenger
                                      journey requests

  Discovery presentation              Map + list

  Verification                        Required before ride discovery

  Design                              Modern, minimal, professional,
                                      native Android

  Advertising                         No ads or ad SDKs

  Imagery                             No AI-generated imagery; use real
                                      map data and native/vector icons

  Deployment                          Portable/containerized; hardware,
                                      Codespaces, or Oracle Cloud can be
                                      evaluated

  Initial geography                   Second Google Earth measurement,
                                      approximately 156.55 km²
  -----------------------------------------------------------------------

The map provider decision is not fully locked. OSRM uses OpenStreetMap
road data for routing. The Android map-rendering provider can be
selected separately.

------------------------------------------------------------------------

## 3. Initial demonstration geography

The user supplied two Google Earth measurements for Chennai.

### Candidate 1 --- broad region

-   Measured area: **673.11 km²**
-   Measured perimeter: **100.96 km**
-   The visible region includes a broader area around Avadi, Tambaram,
    Chromepet, and central Chennai.
-   This is considered too broad for the first routing-engine
    demonstration.

### Candidate 2 --- focused region

-   Measured area: **156.55 km²**
-   Measured radius: **7,072.62 m** (approximately 7.07 km)
-   The visible region includes areas around Pallavaram, Chromepet,
    Pammal, Guindy, Velachery, and the airport.
-   **Selected for the initial RouteFit demonstration.**

These are measurements shown in the user's Google Earth screenshots, not
independently surveyed boundaries. The exact polygon coordinates have
not yet been extracted. Before downloading an OSM extract, create or
obtain a precise polygon/bounding geometry corresponding to the selected
region.

### Recommended initial demo journeys

Use illustrative test journeys such as:

-   Pallavaram → Guindy
-   Chromepet → Velachery
-   Pammal → Guindy
-   Airport → Adambakkam
-   Chromepet → Guindy

These are scenario ideas, not verified route calculations. Use actual
road routing to determine travel times, route geometry, and
compatibility.

### Boundary buffer

Do not clip the road network exactly at the demonstration boundary. Use
a buffered extract so routes near the edge can continue beyond the demo
polygon. The buffer distance should be selected after examining the
route scenarios and data size.

### Expansion

Start with the focused 156.55 km² region. Expand to the larger Chennai
region after RouteFit and the end-to-end ride workflow work reliably.

------------------------------------------------------------------------

## 4. System architecture

The system has an Android application, a central FastAPI server, a
geospatial database, and a dedicated routing engine.

``` text
Android application (Kotlin + Jetpack Compose)
    |
    +-- UI / ViewModels
    |
    +-- Repository layer
    |      |
    |      +-- Room local database
    |      +-- Remote API client
    |      +-- Sync manager
    |
    +-- FastAPI server
           |
           +-- Authentication and users
           +-- Verification
           +-- Ride offers and passenger journeys
           +-- Ride requests and participation
           +-- RouteFit matching service
           |       |
           |       +-- PostGIS candidate retrieval
           |       +-- OSRM road-routing calls
           |       +-- Compatibility scoring
           |
           +-- PostgreSQL + PostGIS
           |
           +-- OSRM routing service
           |
           +-- Optional Redis / background workers
```

### Local Android layer

The local layer is a client-side data and application layer, not an
independent authority for shared ride state.

Responsibilities:

-   Cache profile information.
-   Cache previously viewed rides and journeys.
-   Store local drafts.
-   Queue operations while offline.
-   Synchronize pending changes.
-   Store sync cursors and metadata.
-   Keep the UI responsive.

### Central server layer

The server is the authoritative source for shared data and sensitive
decisions.

Responsibilities:

-   Authentication and authorization.
-   Verification status.
-   Publishing shared rides and passenger journeys.
-   Ride requests and seat allocation.
-   Global discovery.
-   Route matching and ranking.
-   Participant management.
-   Coordination and notifications.
-   Reporting and moderation.

The server must validate every important operation. Never trust the
Android client to enforce verification, permissions, seat availability,
or matching scores.

------------------------------------------------------------------------

## 5. Technology stack

  -----------------------------------------------------------------------
  Component               Proposed technology     Purpose
  ----------------------- ----------------------- -----------------------
  Android language        Kotlin                  Native application

  UI                      Jetpack Compose         Declarative Android UI

  Navigation              Navigation Compose      Screen navigation

  Local database          Room / SQLite           Offline persistence

  Background tasks        WorkManager             Deferred sync and
                                                  retries

  HTTP                    Retrofit + OkHttp       API communication

  Server                  Python + FastAPI        REST API and
                                                  application logic

  Validation              Pydantic                Request/response
                                                  validation

  Database                PostgreSQL              Persistent shared data

  Spatial extensions      PostGIS                 Geospatial queries

  Road routing            OSRM                    Road paths, durations,
                                                  matrices

  Matching                Custom RouteFit         Driver/passenger
                                                  compatibility

  Multi-stop solver       OR-Tools, optional      Complex pickup/drop-off
                          later                   optimization

  Cache/queue             Redis, optional         Caching and background
                                                  work

  Reverse proxy           Nginx, optional         TLS termination and
                                                  routing

  Deployment              Docker Compose          Portable service
                                                  deployment

  Notifications           Firebase Cloud          Push notifications
                          Messaging, proposed     
  -----------------------------------------------------------------------

The exact dependency versions should be selected and pinned when Sprint
1 is implemented.

------------------------------------------------------------------------

## 6. Road routing engine: OSRM

Use a dedicated routing engine instead of implementing road pathfinding
from scratch in Python.

**Selected initial engine:** OSRM (Open Source Routing Machine), using
its MLD routing algorithm initially.

OSRM is a C++ routing engine built around OpenStreetMap road data. It
exposes HTTP APIs that the FastAPI backend can call.

### Relevant OSRM endpoints

  Endpoint                 Purpose
  ------------------------ --------------------------------------------
  `/route/v1/driving/`     Calculate a road route between coordinates
  `/table/v1/driving/`     Calculate travel-time/distance matrices
  `/nearest/v1/driving/`   Snap a coordinate to a nearby road
  `/match/v1/driving/`     Match a GPS trace to the road network

**Important terminology:** OSRM's `/match` endpoint is GPS trace map
matching. It does not match passengers with drivers. Passenger/driver
matching is handled by RouteFit.

### Routing algorithm notes

Routing engines use graph algorithms and preprocessing to make
road-network queries efficient. Relevant concepts include:

-   Contraction Hierarchies (CH)
-   Customizable Route Planning (CRP)
-   Multi-Level Dijkstra (MLD)
-   A\* search and time-dependent routing

OSRM supports CH and MLD approaches. Start with MLD for the initial
deployment. Benchmark the actual Chennai extract and query workload
before considering a different configuration.

### Alternatives considered

  -----------------------------------------------------------------------
  Engine                              Notes
  ----------------------------------- -----------------------------------
  OSRM                                Selected initial option; C++
                                      engine, HTTP API, route and table
                                      services

  Valhalla                            Alternative with tiled graph data
                                      and multimodal/time-dependent
                                      capabilities

  pgRouting                           PostgreSQL extension for graph
                                      routing; may be useful for
                                      database-centric workflows, but not
                                      selected as the initial
                                      high-throughput routing service
  -----------------------------------------------------------------------

Official OSRM project: https://project-osrm.org/

------------------------------------------------------------------------

## 7. Custom passenger/driver matching: RouteFit

**RouteFit** is the proposed name for the custom carpool matching
algorithm.

Its purpose is to determine whether a passenger's requested journey can
fit into a driver's existing route without excessive additional travel.

### RouteFit pipeline

1.  **Candidate retrieval**
    -   Use PostGIS to find geographically relevant driver offers and
        passenger journeys.
    -   Use spatial indexes and appropriate bounding/geography filters.
2.  **Temporal filtering**
    -   Compare requested and offered departure windows.
    -   Reject incompatible journeys.
3.  **Eligibility and availability filtering**
    -   Require eligible, verified participants.
    -   Check ride status and available seats.
    -   Apply user and ride constraints.
4.  **Route insertion**
    -   Test feasible pickup and drop-off positions along the driver's
        journey.
    -   Consider the pickup-before-drop-off ordering requirement.
5.  **Road detour calculation**
    -   Use OSRM route/table calls to estimate actual road travel times
        and distances.
    -   Compare the driver's original journey with the journey including
        the passenger.
6.  **Compatibility scoring**
    -   Score feasible matches using multiple factors.
7.  **Ranking and explanation**
    -   Return ranked matches and explain why each match was suggested.

### Initial weighted score

``` text
S = 0.35R + 0.25T + 0.25D + 0.15P
```

Where:

-   `R` = route compatibility
-   `T` = time compatibility
-   `D` = detour efficiency
-   `P` = pickup/drop-off proximity

The component scores should be normalized to a common scale, such as
0--100.

These weights are initial hypotheses, not validated optimal values. Test
them with synthetic and real-world test scenarios, then tune them.

### Hard constraints versus ranking

A high score must not override a hard constraint.

Hard constraints should include:

-   Verification and eligibility.
-   Ride is active and not cancelled.
-   Sufficient available seats.
-   Pickup and drop-off ordering is feasible.
-   Departure time is compatible.
-   Detour does not exceed the driver's configured maximum.
-   User has not blocked the other participant.
-   Ride and passenger constraints are satisfied.

Only feasible candidates should be ranked.

### Suggested module structure

``` text
server/app/matching/
    candidate_search.py
    eligibility.py
    route_geometry.py
    route_overlap.py
    time_compatibility.py
    route_insertion.py
    detour_calculator.py
    scoring.py
    ranking.py
    explanation.py
```

### OR-Tools as a later extension

Google OR-Tools is an optional later component for more complex
multi-stop vehicle-routing problems.

-   RouteFit: determine whether a passenger journey fits a driver's
    route.
-   OR-Tools: optimize more complex pickup/drop-off sequencing, time
    windows, and vehicle-capacity constraints.

Do not introduce a full vehicle-routing solver into every ordinary match
request. First implement and benchmark the simpler RouteFit workflow.

OR-Tools documentation: https://developers.google.com/optimization

------------------------------------------------------------------------

## 8. Application screen inventory

### A. Authentication and verification

  -----------------------------------------------------------------------
  Screen                              Purpose
  ----------------------------------- -----------------------------------
  Welcome                             Product introduction

  Register                            Account creation

  Login                               Existing account access

  Phone verification                  Verify phone ownership

  Age eligibility                     Establish eligibility for
                                      independent ride coordination

  Identity verification               Verification through an appropriate
                                      provider

  Verification pending                Show review status

  Verification successful             Unlock eligible application
                                      features

  Profile setup                       Name, profile photo, and
                                      preferences
  -----------------------------------------------------------------------

Unverified users should not enter Explore, Publish, or matching. They
can access onboarding, verification status, help, and account settings.

### B. Home and discovery

  Screen              Purpose
  ------------------- --------------------------------------------
  Home                Search and quick actions
  Search filters      Date, time, seats, and preferences
  Search results      Ranked compatible journeys
  Map results         Geographical route comparison
  Ride details        Driver, route, seats, and ride information
  Match explanation   Explain why a journey matched

### C. Ride publishing

There are two first-class workflows.

#### Offer a ride (driver)

1.  Select/add vehicle.
2.  Set origin.
3.  Set destination.
4.  Set departure date/time.
5.  Set available seats.
6.  Set maximum acceptable detour.
7.  Review and publish.

#### Request a ride (passenger)

1.  Set origin.
2.  Set destination.
3.  Set preferred departure time/window.
4.  Set passenger count.
5.  Set acceptable walking distance.
6.  Set acceptable waiting time.
7.  Set optional preferences.
8.  Publish journey request and find matches.

A passenger journey should be a persistent first-class entity, not a
temporary search that disappears when the app closes.

### D. Activity and coordination

-   My offers
-   My requests
-   Incoming requests
-   Sent requests
-   Confirmed rides
-   Ride coordination
-   Ride history

### E. Trust and profile

-   Public profile
-   Verification status
-   Vehicle management
-   Completed ride history
-   Reviews
-   Blocked users
-   Safety reporting
-   Privacy settings
-   Account deletion

------------------------------------------------------------------------

## 9. Main navigation

Use five primary bottom-navigation destinations:

1.  Home
2.  Explore
3.  Publish
4.  Activity
5.  Profile

Individual ride and request workflows should be nested screens, not
additional bottom-navigation destinations.

### Proposed navigation routes

``` text
auth/welcome
auth/register
auth/login

verification/phone
verification/identity
verification/status

main/home
main/explore
main/publish
main/activity
main/profile

search/filters
search/results
search/map

ride/{rideId}
ride/{rideId}/requests
ride/{rideId}/participants

request/{requestId}
coordination/{rideId}

profile/{userId}
settings/privacy
settings/security
```

Use typed navigation arguments where practical rather than constructing
raw route strings throughout the application.

### Main navigation flow

``` text
APP LAUNCH
    |
AUTHENTICATION
    |
VERIFICATION
    |
PROFILE SETUP
    |
MAIN APP
    |
    +-- HOME
    |     +-- Search
    |     +-- Offer a ride
    |     +-- Find a ride
    |
    +-- EXPLORE
    |     +-- Map results
    |     +-- List results
    |     +-- Match details
    |
    +-- PUBLISH
    |     +-- Offer journey
    |     +-- Request journey
    |
    +-- ACTIVITY
    |     +-- Offers
    |     +-- Requests
    |     +-- Confirmed rides
    |     +-- History
    |
    +-- PROFILE
          +-- Verification
          +-- Vehicles
          +-- Privacy
          +-- Security
```

------------------------------------------------------------------------

## 10. REST API contract

Use a versioned API prefix:

``` text
/api/v1/
```

All API request and response bodies use JSON. All production traffic
must use HTTPS.

### Standard success response

``` json
{
  "success": true,
  "data": {},
  "meta": {
    "request_id": "req_123"
  }
}
```

### Standard error response

``` json
{
  "success": false,
  "error": {
    "code": "VERIFICATION_REQUIRED",
    "message": "Complete verification first."
  },
  "meta": {
    "request_id": "req_123"
  }
}
```

### Authentication endpoints

  Method   Endpoint                 Function
  -------- ------------------------ ------------------------------
  POST     `/auth/register`         Create account
  POST     `/auth/login`            Authenticate
  POST     `/auth/refresh`          Refresh access token
  POST     `/auth/logout`           Revoke session
  POST     `/auth/phone/send-otp`   Send phone verification code
  POST     `/auth/phone/verify`     Verify phone
  GET      `/auth/me`               Get current account

Illustrative registration body:

``` json
{
  "email": "user@example.com",
  "password": "example-password",
  "phone": "+91XXXXXXXXXX"
}
```

This is an example only. Passwords must only be transmitted over HTTPS
and stored using a suitable password-hashing algorithm. Never store
plaintext passwords.

### User and verification endpoints

  Method   Endpoint                  Function
  -------- ------------------------- ---------------------------
  GET      `/users/me`               Retrieve own profile
  PATCH    `/users/me`               Update own profile
  GET      `/users/{userId}`         Retrieve public profile
  POST     `/verification/start`     Begin verification
  GET      `/verification/status`    Check verification status
  POST     `/verification/webhook`   Receive provider callback

Identity documents should be handled by an appropriate verification
provider. Avoid storing raw identity documents in the ordinary user
database.

### Ride offer endpoints

  Method   Endpoint            Function
  -------- ------------------- --------------------------
  POST     `/rides`            Create ride offer
  GET      `/rides`            Discover ride offers
  GET      `/rides/{rideId}`   Get ride details
  PATCH    `/rides/{rideId}`   Update ride
  DELETE   `/rides/{rideId}`   Cancel ride
  GET      `/users/me/rides`   List own published rides

Illustrative ride creation:

``` json
{
  "origin": {
    "latitude": 13.0067,
    "longitude": 80.2206
  },
  "destination": {
    "latitude": 13.0108,
    "longitude": 80.2350
  },
  "departure_time": "2026-12-10T08:00:00+05:30",
  "available_seats": 3,
  "max_detour_minutes": 15,
  "vehicle_id": "vehicle_123"
}
```

Coordinates and identifiers above are illustrative, not validated demo
locations.

### Passenger journey endpoints

  Method   Endpoint               Function
  -------- ---------------------- ---------------------------
  POST     `/journeys`            Publish passenger journey
  GET      `/journeys`            Search passenger journeys
  GET      `/journeys/{id}`       Get journey details
  PATCH    `/journeys/{id}`       Update journey
  DELETE   `/journeys/{id}`       Cancel journey
  GET      `/users/me/journeys`   List own journeys

A passenger journey should include:

-   Origin and destination.
-   Preferred departure time or time window.
-   Number of passengers.
-   Acceptable walking distance.
-   Acceptable waiting time.
-   Optional preferences.
-   Journey status.

### Matching endpoints

  Method   Endpoint                        Function
  -------- ------------------------------- --------------------------
  POST     `/matching/search`              Find compatible journeys
  GET      `/matching/{matchId}`           Retrieve match details
  POST     `/matching/{matchId}/explain`   Explain compatibility

Illustrative request:

``` json
{
  "journey_id": "journey_123",
  "limit": 20
}
```

Illustrative response:

``` json
{
  "matches": [
    {
      "match_id": "match_456",
      "ride_id": "ride_789",
      "compatibility_score": 91,
      "route_compatibility": 95,
      "time_compatibility": 90,
      "pickup_compatibility": 88,
      "estimated_detour_minutes": 7
    }
  ]
}
```

All scores are hypothetical. The server calculates them; the Android
application only displays them.

### Ride requests and participation

  Method   Endpoint                 Function
  -------- ------------------------ ------------------------
  POST     `/rides/{id}/requests`   Request a seat
  GET      `/rides/{id}/requests`   View incoming requests
  PATCH    `/requests/{id}`         Accept or reject
  DELETE   `/requests/{id}`         Withdraw request
  GET      `/users/me/requests`     View sent requests

A seat must not be reserved merely because a request was submitted.
Acceptance must perform a transactional availability check to prevent
overbooking.

### Coordination and safety

  Method   Endpoint                     Function
  -------- ---------------------------- ---------------------------
  GET      `/rides/{id}/messages`       Retrieve messages
  POST     `/rides/{id}/messages`       Send message
  GET      `/notifications`             List notifications
  POST     `/notifications/{id}/read`   Mark notification as read
  POST     `/reports`                   Submit safety report
  POST     `/users/{id}/block`          Block user

REST is sufficient for the first working version. WebSockets can be
introduced later for real-time messaging and ride updates.

------------------------------------------------------------------------

## 11. API conventions and security

### HTTP status conventions

  Status   Meaning
  -------- -------------------------------------
  200      Successful retrieval or update
  201      Resource created
  204      Successful deletion
  400      Invalid request
  401      Authentication required
  403      Permission denied
  404      Resource not found
  409      Conflict, such as unavailable seats
  422      Validation failure
  429      Rate limit exceeded
  500      Server error

### Required engineering conventions

-   Use pagination for ride discovery.
-   Use idempotency keys for retryable operations that create or mutate
    shared resources.
-   Use database transactions when accepting ride requests.
-   Use timezone-aware timestamps.
-   Never trust client-supplied matching scores or verification states.
-   Avoid exposing exact home addresses to other users.
-   Log security-sensitive actions without logging passwords or identity
    documents.
-   Enforce authorization on every server endpoint.
-   Apply rate limits to authentication, verification, messaging, and
    reporting endpoints.

### Security design

  -----------------------------------------------------------------------
  Area                                Proposed implementation
  ----------------------------------- -----------------------------------
  Authentication                      Short-lived access tokens and
                                      refresh-token rotation

  Local credentials                   Android Keystore

  Transport                           HTTPS

  Database                            Role-based access control

  Verification                        Trusted external verification
                                      provider

  Location                            Approximate locations before
                                      confirmation

  Messaging                           Restrict access to relevant ride
                                      participants

  Reporting                           Moderation workflow

  Account deletion                    Defined deletion and retention
                                      policy
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Local database and offline synchronization

### Proposed Room tables

  Table                  Purpose
  ---------------------- ------------------------------------------
  `cached_profiles`      Cached profile information
  `cached_rides`         Previously retrieved rides
  `cached_journeys`      Saved passenger journeys
  `pending_operations`   Changes waiting for synchronization
  `cached_matches`       Previously retrieved matches
  `sync_metadata`        Last successful sync cursor and metadata

### Synchronization endpoints

  Method   Endpoint                  Purpose
  -------- ------------------------- ------------------------------
  POST     `/sync/push`              Submit queued changes
  GET      `/sync/pull?cursor=...`   Retrieve server changes
  GET      `/sync/status`            Check synchronization status

### Local architecture

``` text
Compose UI
    |
ViewModel
    |
Repository
    |
    +-- Room database
    |
    +-- Remote API
            |
        FastAPI server
            |
        PostgreSQL
```

### Synchronization behaviour

1.  User saves a journey draft.
2.  Room stores it locally.
3.  If online, the repository submits it to the server.
4.  If offline, it enters `pending_operations`.
5.  WorkManager retries synchronization.
6.  The server validates and processes the operation.
7.  The local record is updated after confirmation.

Drafts can be created offline. Publishing a ride, accepting a passenger,
or confirming a booking requires server confirmation. Never display an
unconfirmed booking as successful.

Conflict resolution, operation ordering, retry policy, and duplicate
prevention must be designed before implementing the full sync system.

------------------------------------------------------------------------

## 13. Database design

Initial relational entities:

  Table                 Purpose
  --------------------- ----------------------------------------------------
  `users`               Account identity and authentication references
  `profiles`            Public profile and verification status
  `vehicles`            Vehicle information and seating capacity
  `rides`               Origin, destination, schedule, and available seats
  `ride_routes`         Geospatial route representation
  `journeys`            Passenger journey requests
  `ride_requests`       Passenger requests and approval status
  `ride_participants`   Confirmed ride participants
  `messages`            Ride-related communication
  `reviews`             Post-ride feedback
  `reports`             Safety reports and moderation records
  `notifications`       User notification records

### Database rules

-   A ride request does not reserve a seat until accepted.
-   Concurrent requests must not overbook available seats.
-   Private identity documents must be separate from public profile
    data.
-   Exact home addresses should not be exposed to other users.
-   Only eligible completed rides should qualify for ride reviews.
-   Verification status must be server-controlled.
-   Geospatial columns should use suitable PostGIS types and spatial
    indexes.

This is the initial entity inventory, not yet a complete migration-ready
schema. Foreign keys, indexes, constraints, enums, and retention
policies remain to be designed.

------------------------------------------------------------------------

## 14. Visual design system

### Design direction

Modern, minimal, professional, native Android.

The application should feel like a polished product rather than a
generic UI template.

### Proposed palette

  Role        Colour
  ----------- -----------
  Primary     `#2563EB`
  Secondary   `#0F766E`
  Main text   `#111827`
  Surface     `#F3F4F6`

These are proposed initial values and can be refined during
implementation.

### Visual principles

-   Material 3 foundation.
-   Carefully designed typography.
-   Consistent 8dp spacing system.
-   Restrained use of shadows.
-   Light and dark themes.
-   Native vector icons.
-   Real map data rather than decorative fake maps.
-   No AI-generated imagery.
-   No advertisements or ad SDKs.
-   Avoid unnecessary third-party tracking SDKs.

### Animation plan

  UI element           Behaviour
  -------------------- ---------------------------------------
  Screen transitions   Smooth navigation transitions
  Search               Subtle loading and result transitions
  Map                  Smooth camera movement
  Ride cards           Small fade/position transitions
  Buttons              Press feedback
  Bottom navigation    Animated selection indicator
  Match discovery      Progressive result appearance

Proposed Jetpack Compose APIs:

-   `AnimatedContent`
-   `AnimatedVisibility`
-   `animateFloatAsState`
-   `updateTransition`

Target consistent 60 FPS, with 120 Hz support where the device allows
it. Avoid animations that delay navigation or unnecessarily consume
resources.

------------------------------------------------------------------------

## 15. Deployment architecture

The backend should be portable and containerized.

### Deployment targets under consideration

  Environment         Intended use
  ------------------- ---------------------------------------------
  User's hardware     Development, testing, possible self-hosting
  GitHub Codespaces   Development and temporary demonstrations
  Oracle Cloud        Potential persistent deployment

Codespaces is better suited to development and temporary demonstrations
than a permanent public production server because of its lifecycle and
usage constraints.

Oracle Cloud should be evaluated for actual regional availability,
compute capacity, storage, network bandwidth, and cost before
committing.

### Proposed service layout

``` text
infrastructure/
    docker-compose.yml
    .env.example

    api/
        Dockerfile

    routing/
        osrm/

    database/
        init.sql
        migrations/

    proxy/
        nginx.conf
```

### Proposed services

-   FastAPI
-   PostgreSQL + PostGIS
-   OSRM
-   Redis (optional)
-   Nginx (optional)

Keep the routing engine and database independently deployable.

### Routing data

OSM extracts and routing graphs can consume substantial storage and RAM.
Start with a limited, buffered Chennai-region extract. Do not download
all of India for the first prototype.

Keep the data-extraction process reproducible and document the source,
extract date, coverage polygon, and routing profile.

------------------------------------------------------------------------

## 16. Development roadmap

### Sprint 1 --- Foundation

-   [ ] Create Android project.
-   [ ] Set up Compose navigation.
-   [ ] Create FastAPI project.
-   [ ] Set up PostgreSQL.
-   [ ] Enable PostGIS.
-   [ ] Establish API response conventions.
-   [ ] Implement authentication skeleton.
-   [ ] Connect Android to FastAPI.

### Sprint 2 --- Core application

-   [ ] Registration and verification.
-   [ ] Profile management.
-   [ ] Offer a ride.
-   [ ] Request a ride.
-   [ ] Explore and discovery.
-   [ ] Ride details.

### Sprint 3 --- Routing and matching

-   [ ] Prepare buffered Chennai OSM extract.
-   [ ] Deploy OSRM with MLD.
-   [ ] Verify route and table API calls.
-   [ ] Integrate PostGIS spatial candidate retrieval.
-   [ ] Implement RouteFit route insertion.
-   [ ] Implement detour calculations.
-   [ ] Implement compatibility ranking.
-   [ ] Implement map and list results.
-   [ ] Add match explanations.

### Sprint 4 --- Coordination

-   [ ] Join requests.
-   [ ] Accept/reject workflow.
-   [ ] Transactional seat allocation.
-   [ ] Participant management.
-   [ ] Messaging.
-   [ ] Notifications.

### Sprint 5 --- Reliability

-   [ ] Offline caching.
-   [ ] Synchronization.
-   [ ] Security testing.
-   [ ] Multi-user testing.
-   [ ] Performance testing.
-   [ ] Demonstration preparation.

------------------------------------------------------------------------

## 17. First end-to-end demonstration

The first meaningful product milestone is a complete workflow across two
separate devices.

1.  User A opens the Android application.
2.  User A registers and completes verification.
3.  User A publishes a ride offer.
4.  User B opens the application on a separate device.
5.  User B registers and completes verification.
6.  User B publishes or searches for a passenger journey.
7.  The backend retrieves candidate journeys.
8.  OSRM calculates road travel times and routes.
9.  RouteFit evaluates compatibility and ranks feasible matches.
10. User B views the result on a map and in a list.
11. User B requests a seat.
12. User A accepts the request.
13. The server transactionally confirms availability and participation.
14. Both users see the confirmed ride.

This is the first complete demonstration target. A functioning
end-to-end workflow is more valuable than several disconnected screens.

------------------------------------------------------------------------

## 18. Immediate implementation priorities

Recommended order:

1.  Establish the repository and project structure.
2.  Get FastAPI running.
3.  Get PostgreSQL + PostGIS running.
4.  Get OSRM running against the focused Chennai extract.
5.  Test one road route and one travel-time matrix.
6.  Build a small RouteFit prototype that compares two journeys.
7.  Create the Android Compose shell.
8.  Connect Android to the API.
9.  Implement registration, verification gating, and the first ride
    workflow.

### Proposed repository structure

``` text
carpool/
    android/
        app/
            src/main/
                java/
                    .../
                        core/
                        data/
                        database/
                        network/
                        sync/
                        features/
                            auth/
                            home/
                            rides/
                            matching/
                            profile/
                            safety/
                        navigation/
                res/

    server/
        app/
            api/
            models/
            schemas/
            services/
            matching/
            security/
            database/
        tests/
        requirements.txt

    infrastructure/
        docker-compose.yml
        .env.example
        api/
        routing/
        database/
        proxy/

    documentation/
        architecture.md
        database.md
        api.md
        routing.md
        matching.md

    README.md
```

------------------------------------------------------------------------

## 19. Open decisions and items not yet implemented

The following should remain explicit rather than being treated as
settled:

-   Android map-rendering provider: Google Maps, OpenStreetMap
    ecosystem, or hybrid.
-   Exact Chennai demonstration polygon coordinates.
-   Exact buffered OSM extract boundary.
-   Final hosting provider.
-   Verification provider and eligibility policy details.
-   Final database schema and migrations.
-   Exact API schemas and pagination conventions.
-   RouteFit score calibration and test methodology.
-   Whether and when to add OR-Tools.
-   Real-time messaging implementation.
-   Notification delivery details.
-   Offline conflict-resolution rules.
-   Production monitoring, backups, and incident response.

### Current recommendation

-   Use the second Google Earth region as the initial Chennai
    demonstration area.
-   Use OSRM with MLD for road routing.
-   Develop RouteFit as a separate custom matching service.
-   Keep OR-Tools optional until multi-stop optimization is needed.
-   Use FastAPI + PostgreSQL/PostGIS.
-   Keep the system Docker-based and portable.
-   Build the Android client with Kotlin, Jetpack Compose, and Room.
-   Prioritize a complete two-user ride workflow before expanding
    features.

------------------------------------------------------------------------

**End of specification --- Carpool initial product and technical plan.**
