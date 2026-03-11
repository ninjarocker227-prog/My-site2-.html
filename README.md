<!DOCTYPE html>
<html>
<head>
    <title>BGMI KD Checker</title>
    <style>
        body {
            background: linear-gradient(135deg, #1f1c2c, #928dab);
            font-family: Arial, sans-serif;
            text-align: center;
            color: white;
            margin-top: 100px;
        }
        .box {
            background: rgba(0,0,0,0.6);
            padding: 30px;
            border-radius: 15px;
            display: inline-block;
        }
        input {
            padding: 10px;
            font-size: 16px;
            border-radius: 5px;
            border: none;
            margin-top: 10px;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            border: none;
            border-radius: 5px;
            background-color: #ff4757;
            color: white;
            cursor: pointer;
            margin-top: 15px;
        }
        button:hover {
            background-color: #e84118;
        }
        #result {
            margin-top: 20px;
            font-size: 18px;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div class="box">
        <h2>What's Your BGMI KD?</h2>
        <input type="number" id="kd" placeholder="Enter your KD">
        <br>
        <button onclick="checkKD()">Check</button>
        <div id="result"></div>
    </div>

    <script>
        function checkKD() {
            var kd = document.getElementById("kd").value;
            var result = document.getElementById("result");

            if(kd === "") {
                result.innerHTML = "Bro at least enter something 😂";
                return;
            }

            result.innerHTML = "Analyzing your skills...";

            setTimeout(function() {
                result.innerHTML = "Even bots play better than you 😂 and you can never defeat Vaibhav in 1v1 TDM!";
            }, 2000);
        }
    </script>

</body>
</html>
