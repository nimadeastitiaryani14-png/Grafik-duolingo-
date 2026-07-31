# Grafik-duolingo-
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Grafik Duolingo</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
  body {
    font-family: "Nunito", sans-serif;
    background: #f7f7f7;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 40px;
  }
 .card {
    background: white;
    padding: 24px;
    border-radius: 20px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    width: 90%;
    max-width: 600px;
  }
  h2 {
    color: #3C3C3C;
    margin-bottom: 16px;
    text-align: center;
  }
  button {
    margin-top: 20px;
    background: #58A700;
    color: white;
    border: none;
    padding: 12px 20px;
    border-radius: 14px;
    font-weight: bold;
    font-size: 16px;
    cursor: pointer;
    transition: transform 0.1s;
  }
  button:active {
    transform: scale(0.95);
  }
</style>
</head>
<body>
  <div class="card">
    <h2>XP Mingguan Kamu 🔥</h2>
    <canvas id="grafik"></canvas>
    <button onclick="acakData()">Acak Data Baru</button>
  </div>

<script>
const ctx = document.getElementById('grafik');
const labels = ['Sen', 'Sel', 'Rab', 'Kam', 'Jum', 'Sab', 'Min'];

const grafik = new Chart(ctx, {
  type: 'bar',
  data: {
    labels: labels,
    datasets: [{
      label: 'XP',
      data: [30, 50, 20, 70, 40, 90, 60],
      backgroundColor: '#58A700',
      borderRadius: 14,
      borderSkipped: false,
      barThickness: 28
    }]
  },
  options: {
    responsive: true,
    animation: {
      duration: 900,
      easing: 'easeOutBounce' // efek mantul kayak duolingo
    },
    scales: {
      y: {
        beginAtZero: true,
        grid: { display: false },
        ticks: { display: false }
      },
      x: {
        grid: { display: false },
        ticks: { color: '#777', font: { weight: 'bold' } }
      }
    },
    plugins: {
      legend: { display: false },
      tooltip: {
        backgroundColor: '#333',
        borderRadius: 10,
        titleFont: { weight: 'bold' }
      }
    }
  }
});

// fungsi buat ganti data biar naik turun
function acakData() {
  grafik.data.datasets[0].data = labels.map(() => Math.floor(Math.random() * 100) + 10);
  grafik.update();
}
</script>
</body>
</html>
