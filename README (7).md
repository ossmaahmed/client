<div align="center">

<img src="public/assets/logo.png" alt="Tawari logo" width="150" />

# طوارئ · Operations Dashboard

**The dispatcher's screen: every incoming emergency, with its location and media, on one board.**

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![Material UI](https://img.shields.io/badge/Material%20UI-5.15-007FFF?logo=mui&logoColor=white)
![API](https://img.shields.io/badge/API-Node.js%20%2B%20MongoDB-339933?logo=node.js&logoColor=white)

</div>

This is the web client of Tawari (طوارئ), the emergency reporting system built as a graduation project. Citizens send reports from the [Flutter app](https://github.com/ossmaahmed/tawari); dispatchers watch them arrive here and close them once help is on the way. The API behind both is [tawariServices](https://github.com/ossmaahmed/tawariServices).

## What a dispatcher does here

- Signs in with the phone number and password of an account that is not a plain `user`. In practice it needs the `admin` role, because the routes the board reads accept `admin` only. Ordinary citizens cannot open the dashboard.
- Watches the board of open emergencies. It refreshes itself every 60 seconds, so a new report shows up without a reload.
- Reads each report: type (fire, ambulance, help), reporter name, contact phone, and coordinates.
- Opens the reporter's position in Google Maps with one click.
- Opens the attached photo, video or voice note in a preview overlay.
- Marks a report resolved, or puts it back to unresolved if it was closed by mistake.
- Reads the counters at the top of the board: registered users, total emergencies, resolved emergencies.
- Switches to the users list to see everyone who has an account, with name, location and national ID.

## Stack

| Layer | Choice | Version |
| --- | --- | --- |
| UI library | React | 18.3.1 |
| Toolchain | Create React App (`react-scripts`) | 5.0.1 |
| Components and icons | Material UI, `@mui/icons-material` | 5.15.20 |
| Routing | `react-router-dom` | 6.23.1 |
| HTTP | `axios` | 1.7.2 |
| Notifications | `react-toastify` | 10.0.5 |
| State | React Context with `useReducer` | built in |
| Styling | MUI theming plus plain CSS per component | |

## Repository layout

```
public/
├── index.html
├── style.css
└── assets/               logo and fallback avatar
src/
├── index.js              providers, router and route table
├── App.js                auth gate, redirects
├── apiCalls.js           every call to the API, and the base URL
├── context/
│   ├── Auth/             login state, token, current user
│   └── Board Data/       board rows and the summary counters
├── pages/
│   ├── login/            phone and password form
│   ├── dashboard/        sidebar, top bar, feed
│   └── loading/          spinner while the session is restored
└── components/
    ├── sidebar/          dashboard and users navigation, logout
    ├── topbar/
    ├── feed/             polls the API every 60 seconds
    ├── infoBox/          one summary counter
    ├── board/            table for emergencies or for users
    ├── emergency/        one emergency row
    └── media/            image, video and audio preview overlay
```

## Routes

| Path | Screen | Access |
| --- | --- | --- |
| `/login` | Sign in | Public |
| `/` | Emergency board with counters | Signed in, role `admin` or `manager` |
| `/users` | Registered users | Signed in, role `admin` or `manager` |

A token is kept in `localStorage`, so a refresh keeps the session. Opening `/` without a token sends you back to `/login`.

## Requirements

- Node.js 18 or newer and npm
- A running instance of [tawariServices](https://github.com/ossmaahmed/tawariServices), with a MongoDB database
- An account with the role `admin` or `manager` in that database

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/ossmaahmed/client.git
   cd client
   ```

2. Install the dependencies:

   ```bash
   npm install
   ```

3. Point the dashboard at your API. Open `src/apiCalls.js` and set the base URL:

   ```js
   export const BASE_URL = "http://localhost:3500";
   ```

   The API allows CORS from `http://localhost:3000` and `http://127.0.0.1:3000` by default, which is where this app runs.

4. Start it:

   ```bash
   npm start
   ```

   The app opens on [http://localhost:3000](http://localhost:3000).

5. Build for production when needed:

   ```bash
   npm run build
   ```

## Making an admin account

Signing up creates a `user`. To open the dashboard, promote that account in MongoDB:

```js
db.users.updateOne({ phone: "01xxxxxxxxx" }, { $set: { role: "admin" } })
```

The role values the API accepts are `user`, `manager` and `admin`.

## API endpoints used

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/auth/login` | Sign in and receive a JWT |
| `GET` | `/user` | Current account, used to check the role |
| `GET` | `/emergency` | All emergency reports |
| `PATCH` | `/emergency/:id` | Toggle resolved / unresolved |
| `GET` | `/emergency/info` | Counters: users, total, resolved |
| `GET` | `/user/all` | All registered users |

Every call except login sends `Authorization: Bearer <token>`.

## Notes

- The board polls once a minute rather than holding a socket open. That is enough for a small desk and keeps the client simple.
- This project uses the default Create React App test setup; there is no component test suite yet.
- Media files are served by the API, so the dashboard needs the API's `BASE_URL` reachable from the browser, not only from the phone.

## Roadmap

- Live updates over WebSocket instead of a one-minute poll
- Filters and search on the board: by type, by status, by date
- A map view of open reports
- Assign a report to a named dispatcher

## Author

**Osama Ahmed** ([@ossmaahmed](https://github.com/ossmaahmed))

## License

Academic project. The source is published for reference; contact the author before reuse.
