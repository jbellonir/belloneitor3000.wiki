<!DOCTYPE html>
<html>
  <head>
    <title>PROJEKT GYM</title>
    <audio controls>
      <source src="https://drive.google.com/uc?export=download&id=1ni2-BM3KSHRK7ZgdMeSJTsK2HDMXG0sG" type="audio/mpeg">
    </audio>
    <script>      
      function openVideo(videoUrl) { 
        document.getElementById("video-popup").style.display = "block";
        document.getElementById("video-popup-overlay").style.display = "block";
        document.getElementById("video").src = videoUrl;
      }
    
      function closeVideo() { 
        document.getElementById("video-popup").style.display = "none";
        document.getElementById("video-popup-overlay").style.display = "none";
        document.getElementById("video").src = "";
      }
    
      function generateCircuit() {
        var videos = [
          "https://drive.google.com/uc?id=1tFn3xk6dCQ2O8lzN-_oJMew4KaPfAdP-",
          "https://drive.google.com/uc?id=1Q_N6gN0Prh38CfPqAevKZzk9LJG0aQR5",
          "https://drive.google.com/uc?id=1W3vEQQFecKE9QcFQq6jtyqLVQcJ8JD5g",
          "https://drive.google.com/uc?id=1Av0fRtCDiPm8pwru3PQC4FFOAxJhYhWM",
          "https://drive.google.com/uc?id=1OsrvNmRz-FnKNmdA-tUKGbKYKyHBmRp_"];
    
        var exercises = [
          "Breakdancer",
          "Sprawlees",
          "Squat sprawls",
          "Tuck jumps",
          "Clean",
          "Burpee",
          "Box jump",
          "Snatch",
          "Devil press",
          "Montain"
        ];
    
        var circuitExercises = [];
        var circuitUrls = [];
    
        // Select 4 random exercises and video URLs
        for (var i = 0; i < 4; i++) {
          var index = Math.floor(Math.random() * exercises.length);
          circuitExercises.push(exercises[index]);
          circuitUrls.push(videos[index]);
          exercises.splice(index, 1);
          videos.splice(index, 1);
        }
    
        // Display the circuit and its videos
        var circuitHtml = "<h2>Circuit1:</h2><ol>";
        for (var i = 0; i < circuitExercises.length; i++) {
          circuitHtml += "<li><a href='#' onclick=\"openVideo('" + circuitUrls[i] + "')\">" + circuitExercises[i] + "</a></li>";
        }
        circuitHtml += "</ol>";
        document.getElementById("Circuit1").innerHTML = circuitHtml;
      }
    </script>
    <script>      
      function openVideo(videoUrl) { 
        document.getElementById("video-popup").style.display = "block";
        document.getElementById("video-popup-overlay").style.display = "block";
        document.getElementById("video").src = videoUrl;
      }
    
      function closeVideo() { 
        document.getElementById("video-popup").style.display = "none";
        document.getElementById("video-popup-overlay").style.display = "none";
        document.getElementById("video").src = "";
      }
    
      function generateCircuit2() {
        var videos = [
        "https://drive.google.com/uc?id=1tFn3xk6dCQ2O8lzN-_oJMew4KaPfAdP-",
          "https://drive.google.com/uc?id=1Q_N6gN0Prh38CfPqAevKZzk9LJG0aQR5",
          "https://drive.google.com/uc?id=1W3vEQQFecKE9QcFQq6jtyqLVQcJ8JD5g",
          "https://drive.google.com/uc?id=1Av0fRtCDiPm8pwru3PQC4FFOAxJhYhWM",
          "https://drive.google.com/uc?id=1OsrvNmRz-FnKNmdA-tUKGbKYKyHBmRp_"];
    
        var exercises = [
          "Breakdancer",
          "Sprawlees",
          "Squat sprawls",
          "Tuck jumps",
          "Clean",
          "Burpee",
          "Box jump",
          "Snatch",
          "Devil press",
          "Montain"
        ];
    
        var circuitExercises = [];
        var circuitUrls = [];
    
        // Select 4 random exercises and video URLs
        for (var i = 0; i < 4; i++) {
          var index = Math.floor(Math.random() * exercises.length);
          circuitExercises.push(exercises[index]);
          circuitUrls.push(videos[index]);
          exercises.splice(index, 1);
          videos.splice(index, 1);
        }
    
        // Display the circuit and its videos
        var circuitHtml = "<h2>Circuit2:</h2><ol>";
        for (var i = 0; i < circuitExercises.length; i++) {
          circuitHtml += "<li><a href='#' onclick=\"openVideo('" + circuitUrls[i] + "')\">" + circuitExercises[i] + "</a></li>";
        }
        circuitHtml += "</ol>";
        document.getElementById("Circuit2").innerHTML = circuitHtml;
      }
    </script>
    <script>      
      function openVideo(videoUrl) { 
        document.getElementById("video-popup").style.display = "block";
        document.getElementById("video-popup-overlay").style.display = "block";
        document.getElementById("video").src = videoUrl;
      }
    
      function closeVideo() { 
        document.getElementById("video-popup").style.display = "none";
        document.getElementById("video-popup-overlay").style.display = "none";
        document.getElementById("video").src = "";
      }
    
      function generateCircuit3() {
        var videos = [
        "https://drive.google.com/uc?id=1tFn3xk6dCQ2O8lzN-_oJMew4KaPfAdP-",
          "https://drive.google.com/uc?id=1Q_N6gN0Prh38CfPqAevKZzk9LJG0aQR5",
          "https://drive.google.com/uc?id=1W3vEQQFecKE9QcFQq6jtyqLVQcJ8JD5g",
          "https://drive.google.com/uc?id=1Av0fRtCDiPm8pwru3PQC4FFOAxJhYhWM",
          "https://drive.google.com/uc?id=1OsrvNmRz-FnKNmdA-tUKGbKYKyHBmRp_"];
    
        var exercises = [
          "Breakdancer",
          "Sprawlees",
          "Squat sprawls",
          "Tuck jumps",
          "Clean",
          "Burpee",
          "Box jump",
          "Snatch",
          "Devil press",
          "Montain"
        ];
    
        var circuitExercises = [];
        var circuitUrls = [];
    
        // Select 4 random exercises and video URLs
        for (var i = 0; i < 4; i++) {
          var index = Math.floor(Math.random() * exercises.length);
          circuitExercises.push(exercises[index]);
          circuitUrls.push(videos[index]);
          exercises.splice(index, 1);
          videos.splice(index, 1);
        }
    
        // Display the circuit and its videos
        var circuitHtml = "<h2>Circuit3:</h2><ol>";
        for (var i = 0; i < circuitExercises.length; i++) {
          circuitHtml += "<li><a href='#' onclick=\"openVideo('" + circuitUrls[i] + "')\">" + circuitExercises[i] + "</a></li>";
        }
        circuitHtml += "</ol>";
        document.getElementById("Circuit3").innerHTML = circuitHtml;
      }
    </script>
    <script>      
      function openVideo(videoUrl) { 
        document.getElementById("video-popup").style.display = "block";
        document.getElementById("video-popup-overlay").style.display = "block";
        document.getElementById("video").src = videoUrl;
      }
    
      function closeVideo() { 
        document.getElementById("video-popup").style.display = "none";
        document.getElementById("video-popup-overlay").style.display = "none";
        document.getElementById("video").src = "";
      }
    
      function generateCircuit4() {
        var videos = [
        "https://drive.google.com/uc?id=1tFn3xk6dCQ2O8lzN-_oJMew4KaPfAdP-",
          "https://drive.google.com/uc?id=1Q_N6gN0Prh38CfPqAevKZzk9LJG0aQR5",
          "https://drive.google.com/uc?id=1W3vEQQFecKE9QcFQq6jtyqLVQcJ8JD5g",
          "https://drive.google.com/uc?id=1Av0fRtCDiPm8pwru3PQC4FFOAxJhYhWM",
          "https://drive.google.com/uc?id=1OsrvNmRz-FnKNmdA-tUKGbKYKyHBmRp_"];
    
        var exercises = [
          "Breakdancer",
          "Sprawlees",
          "Squat sprawls",
          "Tuck jumps",
          "Clean",
          "Burpee",
          "Box jump",
          "Snatch",
          "Devil press",
          "Montain"
        ];
    
        var circuitExercises = [];
        var circuitUrls = [];
    
        // Select 4 random exercises and video URLs
        for (var i = 0; i < 4; i++) {
          var index = Math.floor(Math.random() * exercises.length);
          circuitExercises.push(exercises[index]);
          circuitUrls.push(videos[index]);
          exercises.splice(index, 1);
          videos.splice(index, 1);
        }
    
        // Display the circuit and its videos
        var circuitHtml = "<h2>Circuit4:</h2><ol>";
        for (var i = 0; i < circuitExercises.length; i++) {
          circuitHtml += "<li><a href='#' onclick=\"openVideo('" + circuitUrls[i] + "')\">" + circuitExercises[i] + "</a></li>";
        }
        circuitHtml += "</ol>";
        document.getElementById("Circuit4").innerHTML = circuitHtml;
      }
    </script>
    <style>
      #video-popup-overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0,0,0,0.5);
        display: none;
      }
      
      #video-popup {
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        width: 640px;
        height: 360px;
        background-color: #fff;
        display: none;
      }
      
      #video-popup-header {
        background-color: #333;
        color: #fff;
        padding: 10px;
        text-align: right;
      }
      
      #video {
        width: 100%;
        height: 100%;
      }

      body 
      { background-color: grey;
        background-size: cover;
        color: white}
    </style>
  </head>
  <body>
    <h1 style="margin-bottom: 20px;">BIENVENIDOS A BELLONEITOR 3000</h1>

    <h1 style="margin-bottom: 20px;"> by Projekt Gym</h1>

    <p>Preparado?!</p>  

    <div style="text-align: center"><button style="font-size: 15px; padding: 10px 20px;" onclick="generateCircuit(); generateCircuit2(); generateCircuit3(); generateCircuit4()">GO!!</button></div>
    
    <div id="Circuit1"><h2>Circuito 1</h2></div>
    <div id="Circuit2"><h2>Circuito 2</h2></div>    
    <div id="Circuit3"><h2>Circuito 3</h2></div>
    <div id="Circuit4"><h2>Circuito 4</h2></div>

    <div id="video-popup-overlay" onclick="closeVideo()"></div>
    <div id="video-popup">
      <div id="video-popup-header">
        <button onclick="closeVideo()">Close</button>
      </div><iframe id="video" src="" frameborder="0" allowfullscreen></iframe></div>
    <style>
      h1, p {text-align: center; margin: 0 auto}
      #Circuit1 h2, #Circuit2 h2, #Circuit3 h2, #Circuit4 h2 {text-align: left}
    </style>
  </body>
  </html>
  

