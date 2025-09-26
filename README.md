# IndeX.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Health System Dashboard</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <nav>
            <ul>
                <li><a href="                     
                <li><a href="#">Patients</a></li>
                <li><a href="                   
                <li><a href="#">Appointments</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <section class="dashboard-section">
            <h2>Health System Dashboard</h2>
            <div class="card">
                <h3>Total Patients</h3>
                <p>1000</p>
            </div>
            <div class="card">
                <h3>Total Doctors</h3>
                <p>50</p>
            </div>
            <div class="card">
                <h3>Total Appointments</h3>
                <p>5000</p>
            </div>
        </section>
        <section class="charts-section">
            <h2>Patient Distribution</h2>
            <div id="chart1"></div>
            <h2>Doctor Availability</h2>
            <div id="chart2"></div>
        </section>
    </main>
    <script src="script.js"></script>
</body>
</html>
  
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
}

header {
    background-color: #333;
    color: #fff;
    padding: 1em;
    text-align: center;
}

header nav ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    justify-content: space-between;
}

header nav ul li {
    margin-right: 20px;
}

header nav a {
    color: #fff;
    text-decoration: none;
}

main {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2em;
}

.dashboard-section {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
}

.card {
    background-color: #f7f7f7;
    padding: 1em;
    margin: 10px;
    width: 200px;
    box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.charts-section {
    margin-top: 20px;
}

#chart1, #chart2 {
    width: 500px;
    height: 300px;
    border: 1px solid #ddd;
    margin: 10px;
    // Create a simple bar chart
const chart1 = document.getElementById('chart1');
const chart2 = document.getElementById('chart2');

// Data for the charts
const chartData1 = [
    { label: 'Cardiology', value: 200 },
    { label: 'Neurology', value: 150 },
    { label: 'Oncology', value: 300 },
    { label: 'Pediatrics', value: 100 },
];

const chartData2 = [
    { label: 'Dr. Smith', value: 10 },
    { label: 'Dr. Johnson', value: 8 },
    { label: 'Dr. Williams', value: 12 },
    { label: 'Dr. Brown', value: 9 },
];

// Function to create a chart
function createChart(chartElement, data) {
    const chartCanvas = document.createElement('canvas');
    chartElement.appendChild(chartCanvas);

    const ctx = chartCanvas.getContext('2d');
    const chart = new Chart(ctx, {
        type: 'bar',
        data: {
            labels: data.map(item => item.label),
            datasets: [{
                label: 'Chart Data',
                data: data.map(item => item.value),
                backgroundColor: 'rgba(255, 99, 132, 0.2)',
                borderColor: 'rgba(255, 99, 132, 1)',
                borderWidth: 1
            }]
        },
        options: {
            scales: {
                y: {
                    beginAtZero: true
                }
            }
        }
    });
}

// Create the charts
createChart(chart1, chartData1);
createChart(chart2,

