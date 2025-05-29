Welcome to the -2 wiki!
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>福利厚生型家賃補助シミュレーター</title>
  <style>
    body {
      font-family: sans-serif;
      padding: 20px;
      background-color: #f9f9f9;
    }
    h2 {
      color: #2c3e50;
    }
    label {
      display: block;
      margin-top: 10px;
    }
    input, select {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      background-color: #27ae60;
      color: white;
      padding: 10px;
      margin-top: 20px;
      width: 100%;
      border: none;
      border-radius: 5px;
      font-size: 16px;
    }
    #result {
      margin-top: 20px;
      padding: 15px;
      background-color: #ecf0f1;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <h2>🏡 福利厚生型家賃補助 シミュレーター</h2>
  <p>以下の項目を入力してください👇</p>

  <label>月収（額面）</label>
  <input type="number" id="salary" placeholder="例: 400000">

  <label>家賃</label>
  <input type="number" id="rent" placeholder="例: 100000">

  <label>会社負担額</label>
  <input type="number" id="companySupport" placeholder="例: 30000">

  <label>扶養人数</label>
  <select id="dependents">
    <option value="0">0人</option>
    <option value="1">1人</option>
    <option value="2">2人</option>
  </select>

  <label>年齢</label>
  <input type="number" id="age" placeholder="例: 30">

  <button onclick="simulate()">シミュレーション実行</button>

  <div id="result"></div>

  <script>
    function simulate() {
      const salary = parseInt(document.getElementById("salary").value);
      const rent = parseInt(document.getElementById("rent").value);
      const companySupport = parseInt(document.getElementById("companySupport").value);
      const dependents = parseInt(document.getElementById("dependents").value);
      const age = parseInt(document.getElementById("age").value);

      if (!salary || !rent || isNaN(companySupport) || isNaN(age)) {
        document.getElementById("result").innerHTML = "<span style='color:red;'>すべての項目を正しく入力してください。</span>";
        return;
      }

      let insurance_rate = age < 40 ? 0.145 : 0.155;
      let employment_insurance = 0.003;
      let income_tax = 0.035 - dependents * 0.005;
      let resident_tax = 0.05;

      let deductions_normal = salary * (insurance_rate + employment_insurance + income_tax + resident_tax);
      let net_normal = salary - deductions_normal - rent;

      const rentDeducted = rent * 0.7;
      let taxable_benefit = salary - rentDeducted;
      let deductions_benefit = taxable_benefit * (insurance_rate + employment_insurance + income_tax + resident_tax);
      let net_benefit = salary - deductions_benefit - rentDeducted;

      let diff = net_benefit - net_normal;

      document.getElementById("result").innerHTML = `
        🌐 通常の手取り（月）：<b>${Math.floor(net_normal).toLocaleString()}円</b><br>
        🌱 福利厚生制度の手取り（月）：<b>${Math.floor(net_benefit).toLocaleString()}円</b><br>
        ✅ 差額（節税メリット）：<b style="color:green;">${Math.floor(diff).toLocaleString()}円</b><br>
        💰 年間ベースで：<b style="color:green;">${Math.floor(diff * 12).toLocaleString()}円</b> の手取り増加！<br>
        🏢 会社負担額：<b>${companySupport.toLocaleString()}円</b>（家賃の${Math.floor(companySupport / rent * 100)}%）<br>
      `;
    }
  </script>
</body>
</html>
