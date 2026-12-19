# Ex08 CAMU Schedule using Bootstrap
## Date:12/12/26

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
```
<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body>

    <nav class="navbar bg-primary text-white p-3">
        <h3>CAMU Schedule</h3>
    </nav>

    <div class="container mt-4">

        <h2 class="text-center text-primary">Class Timetable</h2>

        <div class="table-responsive">

        <table class="table table-bordered table-striped table-hover text-center">

            <tr class="table-primary">
                <th>Day</th>
                <th>9-10 AM</th>
                <th>10-11 AM</th>
                <th>11-12 PM</th>
            </tr>

            <tr>
                <td>Monday</td>
                <td>Maths</td>
                <td>Python</td>
                <td>Physics</td>
            </tr>

            <tr>
                <td>Tuesday</td>
                <td>Python</td>
                <td>English</td>
                <td>Maths</td>
            </tr>

            <tr>
                <td>Wednesday</td>
                <td>Physics</td>
                <td>Maths</td>
                <td>Python</td>
            </tr>

            <tr>
                <td>Thursday</td>
                <td>English</td>
                <td>Python</td>
                <td>Physics</td>
            </tr>

            <tr>
                <td>Friday</td>
                <td>Maths</td>
                <td>Physics</td>
                <td>English</td>
            </tr>

        </table>

        </div>
    </div>

    <footer class="bg-primary text-white text-center p-3">
        Created by Jeffia Joy
    </footer>

</body>
</html>
```

## OUTPUT:
![alt text](<../Screenshot 2026-12-20 003623.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
