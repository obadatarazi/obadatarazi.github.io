# FireGuard

> A forest-fire detection system built by a team of four as our final-year project at Damascus University. I was the backend developer.

From the portfolio of Obada Altarazi. Page: https://obadatarazi.github.io/projects/fireguard

- Year: 2025
- Role of Obada Altarazi: Backend developer
- Team: Four students
- Grade: 91/100

## The need

Forest fires spread fast and are often noticed late. FireGuard puts sensor nodes in the forest to measure temperature, smoke and gas, so that fire centres and firefighters can act early.

## My part: the backend

- **Sensor readings:** The API stores what the devices report, and a reading marked as dangerous opens a fire record.
- **Fire response:** Fires are assigned to fire brigades as tasks, and updating a task changes the status of its fire.
- **Secured APIs:** One for the team’s dashboard and one for the firefighters’ mobile app, with token sign-in and role permissions.
- **Records:** Forests, fire centres, brigades, vehicles, devices and emergency requests, kept in MySQL.

My teammates built the sensor nodes, the gateway, the dashboard and the mobile app. The backend is what connects them.

## Built with

Symfony, PHP, MySQL, REST APIs, JWT.
