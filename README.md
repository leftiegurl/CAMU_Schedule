# Ex08 CAMU Schedule using Bootstrap
## Date:09.12.2026
## NAME: DHARSHA.S
## REFERENCE: 26014588

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>CAMU Weekly Timetable</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">

    <style>
        body {
            background: #f3f5fa;
            font-family: Arial, sans-serif;
        }

        .header {
            background: #243b67;
            color: white;
            padding: 25px;
            border-radius: 12px;
        }

        .info-card {
            background: white;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 2px 8px #ddd;
        }

        .day-btn {
            min-width: 90px;
        }

        .day-btn.active {
            background: #243b67;
            color: white;
        }

        .table th {
            background: #243b67;
            color: white;
        }

        .subject {
            font-weight: bold;
            color: #243b67;
        }
    </style>
</head>

<body>

<div class="container py-4">

    <div class="header mb-4">
        <h2>CAMU - Student Timetable</h2>
        <p class="mb-0">Weekly Academic Schedule | CSE</p>
    </div>

    <div class="row g-3 mb-4">

        <div class="col-md-4">
            <div class="info-card">
                <h6>Working Days</h6>
                <h3>6 Days</h3>
            </div>
        </div>

        <div class="col-md-4">
            <div class="info-card">
                <h6>College Hours</h6>
                <h3>9 AM - 4 PM</h3>
            </div>
        </div>

        <div class="col-md-4">
            <div class="info-card">
                <h6>Selected Day</h6>
                <h3 id="selectedDay">Monday</h3>
            </div>
        </div>

    </div>

    <!-- Day Selection -->

    <div class="info-card mb-4">

        <h5 class="mb-3">Select a Day</h5>

        <div class="d-flex flex-wrap gap-2">

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Monday')">Monday</button>

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Tuesday')">Tuesday</button>

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Wednesday')">Wednesday</button>

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Thursday')">Thursday</button>

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Friday')">Friday</button>

            <button class="btn btn-outline-primary day-btn"
                onclick="showDay('Saturday')">Saturday</button>

        </div>

    </div>

    <!-- Timetable -->

    <div class="info-card">

        <div class="d-flex justify-content-between mb-3">
            <h4 id="tableTitle">Monday Timetable</h4>

            <span class="badge bg-success p-2"
                  id="periodCount">6 Periods</span>
        </div>

        <div class="table-responsive">

            <table class="table table-bordered text-center align-middle">

                <thead>
                    <tr>
                        <th>Period</th>
                        <th>Time</th>
                        <th>Subject</th>
                    </tr>
                </thead>

                <tbody id="timetableBody"></tbody>

            </table>

        </div>

    </div>

    <p class="text-center text-muted mt-4">
        CAMU Student Portal | Weekly Schedule
    </p>

</div>

<script>

const schedule = {

    Monday: [
        ["1", "9:00 - 9:50", "Python Programming"],
        ["2", "9:50 - 10:40", "Computer Architecture"],
        ["3", "10:50 - 11:40", "Communicative English"],
        ["4", "11:40 - 12:30", "Engineering Mechanics and Product Development"],
        ["5", "1:30 - 2:20", "Fundamentals of Web Application"],
        ["6", "2:20 - 3:10", "Cyber Law and Compliance"]
    ],

    Tuesday: [
        ["1", "9:00 - 9:50", "Computer Architecture"],
        ["2", "9:50 - 10:40", "Python Programming"],
        ["3", "10:50 - 11:40", "Career Development Skills"],
        ["4", "11:40 - 12:30", "Fundamentals of Web Application"],
        ["5", "1:30 - 2:20", "Communicative English"],
        ["6", "2:20 - 3:10", "Engineering Mechanics and Product Development"]
    ],

    Wednesday: [
        ["1", "9:00 - 9:50", "Cyber Law and Compliance"],
        ["2", "9:50 - 10:40", "Python Programming"],
        ["3", "10:50 - 11:40", "Computer Architecture"],
        ["4", "11:40 - 12:30", "Career Development Skills"],
        ["5", "1:30 - 2:20", "Fundamentals of Web Application"],
        ["6", "2:20 - 3:10", "Communicative English"]
    ],

    Thursday: [
        ["1", "9:00 - 9:50", "Engineering Mechanics and Product Development"],
        ["2", "9:50 - 10:40", "Computer Architecture"],
        ["3", "10:50 - 11:40", "Python Programming"],
        ["4", "11:40 - 12:30", "Cyber Law and Compliance"],
        ["5", "1:30 - 2:20", "Career Development Skills"],
        ["6", "2:20 - 3:10", "Fundamentals of Web Application"]
    ],

    Friday: [
        ["1", "9:00 - 9:50", "Communicative English"],
        ["2", "9:50 - 10:40", "Python Programming"],
        ["3", "10:50 - 11:40", "Computer Architecture"],
        ["4", "11:40 - 12:30", "Engineering Mechanics and Product Development"],
        ["5", "1:30 - 2:20", "Cyber Law and Compliance"],
        ["6", "2:20 - 3:10", "Career Development Skills"]
    ],

    Saturday: [
        ["1", "9:00 - 9:50", "Fundamentals of Web Application"],
        ["2", "9:50 - 10:40", "Python Programming"],
        ["3", "10:50 - 11:40", "Engineering Mechanics and Product Development"],
        ["4", "11:40 - 12:30", "Computer Architecture"]
    ]

};

function showDay(day) {

    const body = document.getElementById("timetableBody");

    body.innerHTML = "";

    document.getElementById("selectedDay").innerText = day;

    document.getElementById("tableTitle").innerText =
        day + " Timetable";

    document.getElementById("periodCount").innerText =
        schedule[day].length + " Periods";

    document.querySelectorAll(".day-btn").forEach(button => {

        button.classList.toggle(
            "active",
            button.innerText === day
        );

    });

    schedule[day].forEach(item => {

        body.innerHTML += `
            <tr>
                <td>${item[0]}</td>
                <td>${item[1]}</td>
                <td class="subject">${item[2]}</td>
            </tr>
        `;

    });

}

const today = new Date().toLocaleDateString("en-US", {
    weekday: "long"
});

showDay(schedule[today] ? today : "Monday");

</script>

</body>
</html>

## OUTPUT:
## <img width="1867" height="891" alt="Screenshot 2026-12-15 105048" src="https://github.com/user-attachments/assets/552f3f15-454c-417e-93d4-f6705c6ec675" />
## <img width="1843" height="861" alt="Screenshot 2026-12-15 105119" src="https://github.com/user-attachments/assets/77ec2f2e-bc48-4dd4-b4bd-5db71923d289" />

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
