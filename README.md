<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Rút gọn link</title>
<style>
body { font-family: Arial; text-align: center; padding: 50px; }
input, button { padding: 10px; margin: 10px; }
</style>
</head>
<body>

<h2>Web rút gọn link</h2>

<input type="text" id="longUrl" placeholder="Nhập link dài...">
<button onclick="shorten()">Rút gọn</button>

<p id="result"></p>

<script>
function shorten() {
    let url = document.getElementById("longUrl").value;

    if (!url.startsWith("http")) {
        alert("Link không hợp lệ!");
        return;
    }

    let short = "https://webcuaban/" + Math.random().toString(36).substring(7);
    document.getElementById("result").innerHTML = "Link rút gọn: " + short;
}
</script>

</body>
</html>
