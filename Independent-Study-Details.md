# Independent Study Details

This page holds the schedule and details created during the initial planning and development time during the summer independent study.

## Planned Technologies

* API Language: [Rust](https://www.rust-lang.org/)
* Package & Configuration manager: [Cargo](https://github.com/rust-lang/cargo/)
* Code coverage: [Tarpaulin](https://github.com/xd009642/tarpaulin)
* Benchmarking tools: tbd
* Rest API testing: [Postman](https://www.postman.com/)
* Deployment: [Docker](https://www.docker.com/)
* Documentation: [Rust Doc](https://doc.rust-lang.org/rustdoc/index.html)
* Database: [PostgreSQL](https://www.postgresql.org/)
* API Framework: [Rocket](https://rocket.rs/)

## Planned Feature Set

* Ability to create an account and login with that account
* Ability to assign different role types (guest, member, admin)
* Guests can see public threads
* Members can see all threads, make threads and comments, and can edit their comments / delete them. They can also delete their threads only if no one but them has commented on it.
* Admins have the ability to do all CRUD operations (create/read/update/delete) on threads and comments, except edit comments from other users).
* Members/Admins should be able to add links, texts, and pictures in their comments.

## Planned Weekly Sprints

|Week|Functionality|Actionable Items|
--- | --- | ---
|Week 1 (May 16)|ability to sign up / login|support basic login functionality via the API (basic auth)|
|Week 2 (May 23)|ability to sign up / login with specific roles|support role based login via the API (basic auth)|
|Week 3 (May 30)|add front end support for logging in & seeing account details|initial build of front end website with login support|
|Week 4 (June 6)|ability to view and create threads|ability to view and create text threads via the API|
|Week 5 (June 13)|ability to view and create threads|ability to view and create text threads via the GUI|
|Week 6 (June 20)|ability to view and create comments|ability to view and create text comments via the API|
|Week 7 (June 27)|ability to view and create comments|ability to view and create text comments via the GUI|
|Week 8 (July 4)|add links and photo support in threads & comments|add links and photo support in threads & comments via the API|
|Week 9 (July 11)|add links and photo support in threads & comments|add links and photo support in threads & comments via the GUI|
|Week 10 (July 18)|add ability for admins to access CRUD operations for everything|add ability for admins to access CRUD operations for everything via the API & GUI|

## Completed Work

|Week|Items Completed|
--- | --- |
|Week 1 (May 16)|First independent study meeting, initial details & expectations. Updated the API repository.|
|Week 2 (May 23)|Organization setup and other wiki changes, set up initial member resource API design, started writing endpoints|
|Week 3 (May 30)|Writing the website code and publishing it live! (HTTPS certs, etc.)|
|Week 4 (June 6)|Live `git push live` demo, created posts page, login and signup modals|
|Week 5 (June 13)|Main focus was front end architecture planning and review during the meeting|
|Week 6 (June 20)|Rust Rocket 0.5rc01 update, front end account page & architecture|
|Week 7 (June 27)|Contract based communication with the Rust API|
|Week 8 (July 4)|Connecting Rust API and the front end, Options call issues|
|Week 9 (July 11)|Frontend now successfully calls the backend, fixed Rust options and cors issues!!! 🎉|
|Week 10 (July 18)|Formalized more API contracts, add support calling the API!|
|Week 11 (July 25)|Update Rust Auth to utilize auth via body, massive frontend & backend updates|
|Week 12 (August 1)|Completion of the app, integrating database support, finalizing the API and front end|
|Week 13 (August 8)|Demo week! Meeting on Monday for final independent study review|

## Completed Work (detailed)

### Week 1

- Met Monday 5/20
- First independent study meeting. Went over the expectations for the summer, finalized the weekly meeting schedule, and went into more detail about the project.
- Set up initial Rust "Hello world" project in the grapefruit-api repo.
- The meeting happened near the end of week 1, so there was not much time to plan for other items.

### Week 2

- Met Monday 5/24 discussing week 1 and the plan for week 2.
- Created web repo ([here](https://github.com/grapefruit-forum/grapefruit-web)) and started testing different front end technologies. Experimented with the first look and feel of the forum main page. Need to decide how the final front end will be (and what it will be built with)
- Added initial Rust Rocket starting template to the grapefruit-api repo.
- Created a GitHub organization for the project, moved the two existing repositories there
- Updated the wiki format
- Add initial member resource API routes design to [this](API-Design-(v1)) page
- Started building the "front end" of the api, adding the `/v1/member` routes (GET, POST, etc)

### Week 3

- Met Wednesday 6/9 discussing how the past week went
- Added first revision of website code to the `grapefruit-web` repository
- Set up website code to push live to [grapefruit.coltonhurst.com](https://grapefruit.coltonhurst.com)
- Set up git push to remote server
- Set up HTTPS certs on linux with [certbot](https://certbot.eff.org/) via [Let's Encrypt](https://letsencrypt.org/)
- Did minor changes to the Grapefruit organization, normalizing the naming convention
- More research into the Rust API

### Week 4

- Met Monday 6/14 discussing the week, as well as the `git push live` to the server setup
- Live demo of `git push live`
- Turned the homepage into example posts page
- Added like and comment sections to a post section
- Added alphabetically colored tags to post section
- Created login modal
- Created signup modal
- Turned the About page into a modal

### Week 5

- Met Monday 6/21 discussing the week, and reviewing project architecture
- Designed front end architecture
- Split JS files into page focused and form focused (index.html with index.js, and api-handler.js for handling the api's, etc)
- Proposed front end design architecture, was approved
- Planned following week
- Talked about Rust 0.5 release and plans

### Week 6

- Met Tuesday June 29 discussing the week & assistance with Rust
- If time, help questions regarding front end `focus()` and dropdown questions after Rust questions
- Upgraded Rust Rocket framework to `0.5-RC01`
- Rewrote v1 member endpoints
- Added start of contract based implementation in Rust
- Added front end architecture diagram
- Added front end account page (simulating log in?)

### Week 7

- Met Tuesday
- Complete Rust API overhaul, now properly accepting requests based on contracts defined as structs
- Discussing Rust and API implementation

### Week 8

- Met Tuesday
- Showed front end and API running, main goal was connecting them
- Ran into issues with COORS & Rust Rocket framework Options calls

### Week 9

- Met Friday
- Showed front end finally communicating with the Rust API!
- Showed implementation using `rocket_cors` crate, with the fairings implementation
- Showed fixed cors / options request issues on the server side
- Calling from JS with new Fetch API

### Week 10

- Met via Zoom
- Planning design & architecture and needed routes
- Formalized more contracts on the Rust API level (the Post and Comment contracts)
- Added support for the front end calling the Rust backend

### Week 11

- Met via Zoom
- Massive front end updates
  - Update member signup
  - Add functioning account status in navbar
  - Add member object to local storage
  - Support login
  - Update readme and comments in api-handler
  - Add all routes to api-handler
  - Fix login and signup funcs in api-handler. Add getPosts func
  - Add login and signup modal validation
  - Cleanup login and signup routes
- Massive backend updates
  - Add body auth for member signup
  - Update allowed origin
  - Allow fake login
  - Update API to use body auth rather than via headers
    - Proper way is via the `Authorization` header, but for now doing it via the body as tackling Rust Rocket Request Guards will take a lot of time to implement properly. We recognize this would be changed in the future for a production release.

### Week 12

- Met 2x this week via Zoom
- This week contains the most work out of any for the entire project. We spent significant time getting async database connections working in Rust to connect Rust and the PostgreSQL database.
- The entirety of the front-end and back-end has been completed (to the MVP point)
  - login working via the database
  - updating an account working, will update through the whole stack to the database
  - ability to create and get posts
  - ability to like posts
  - ability to update your account through the account modification modal
- At this point, the forum supports showing and creating posts, logging in / signing out and updating your account details, the ability to like posts, full data persistence via the database, etc.
- The api is built with Rust and uses many powerful and complex features: optionals, async connections, fairings for CORS support, crate integrations, and more.
- The database scripts have also been added in a new scripts repository here: [https://github.com/grapefruit-forum/grapefruit-db](https://github.com/grapefruit-forum/grapefruit-db)

### Week 13

Met via Zoom to demo the final project.

Overall this project has been a ton of fun. Given more time, there would be more things that would be supported, such as comments on posts, more advanced post controls, a UI that brings more options, and many design choices would be updated to better support a production environment. However, a lot was accomplished in the summer, utilizing a PostgreSQL database, a Rust API, and a UI built in clean HTML / CSS / JS. Vanilla JS was used.