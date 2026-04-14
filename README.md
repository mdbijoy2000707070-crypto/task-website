# task-website
<!DOCTYPE html>
<html>
<head>
  <title>Task Earn Website</title>

  <style>
    body {
      font-family: Arial;
      background: linear-gradient(45deg, #4facfe, #00f2fe);
      text-align: center;
      color: white;
    }

    .box {
      background: white;
      color: black;
      padding: 20px;
      margin: 20px auto;
      width: 330px;
      border-radius: 15px;
    }

    input, button {
      padding: 10px;
      margin: 5px;
      width: 90%;
    }

    button {
      background: #4facfe;
      color: white;
      border: none;
    }
  </style>
</head>

<body>

<h1>💰 Task Earn Website</h1>

<div class="box">
  <h3>Login / Register</h3>
  <input type="email" id="email" placeholder="Email">
  <input type="password" id="password" placeholder="Password">
  <button onclick="register()">Register</button>
  <button onclick="login()">Login</button>
</div>

<div class="box">
  <h2>Balance: ৳ <span id="balance">0</span></h2>
</div>

<div class="box">
  <h2>Tasks</h2>
  <div id="tasks"></div>
</div>

<div class="box">
  <h3>Withdraw</h3>
  <input type="text" id="number" placeholder="bKash/Nagad Number">
  <button onclick="withdraw()">Request Withdraw</button>
</div>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-auth.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-firestore.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.0/firebase-storage.js"></script>

<script>
const firebaseConfig = {
  apiKey: "YOUR_KEY",
  authDomain: "YOUR_DOMAIN",
  projectId: "YOUR_ID",
  storageBucket: "YOUR_BUCKET"
};

firebase.initializeApp(firebaseConfig);

const auth = firebase.auth();
const db = firebase.firestore();
const storage = firebase.storage();

let userId;

// Register
function register() {
  let email = email.value;
  let password = password.value;

  auth.createUserWithEmailAndPassword(email, password)
    .then(user => {
      userId = user.user.uid;
      db.collection("users").doc(userId).set({
        balance: 0,
        lastTaskDate: ""
      });
      alert("Registered!");
    });
}

// Login
function login() {
  let emailVal = document.getElementById("email").value;
  let passVal = document.getElementById("password").value;

  auth.signInWithEmailAndPassword(emailVal, passVal)
    .then(user => {
      userId = user.user.uid;
      loadUser();
      loadTasks();
    });
}

// Load user
function loadUser() {
  db.collection("users").doc(userId).get()
    .then(doc => {
      document.getElementById("balance").innerText = doc.data().balance;
    });
}

// Load tasks
function loadTasks() {
  db.collection("tasks").get().then(snapshot => {
    let html = "";

    snapshot.forEach(doc => {
      let t = doc.data();

      html += `
        <div style="border:1px solid black; margin:10px; padding:10px;">
          <h3>${t.title}</h3>

          <a href="${t.link}" target="_blank">
            <button>Open Task</button>
          </a>

          <input type="file" id="file-${doc.id}">
          <button onclick="uploadProof('${doc.id}', ${t.reward})">
            Submit Screenshot (+৳${t.reward})
          </button>
        </div>
      `;
    });

    document.getElementById("tasks").innerHTML = html;
  });
}

// Upload Screenshot
function uploadProof(taskId, reward) {
  let file = document.getElementById("file-" + taskId).files[0];

  if (!file) {
    alert("Please upload screenshot!");
    return;
  }

  let ref = storage.ref("proofs/" + userId + "_" + Date.now());
  
  ref.put(file).then(() => {
    ref.getDownloadURL().then(url => {

      db.collection("proofs").add({
        user: userId,
        taskId: taskId,
        image: url,
        status: "pending"
      });

      alert("Screenshot Submitted!");

    });
  });
}

// Withdraw
function withdraw() {
  let number = document.getElementById("number").value;

  db.collection("withdraws").add({
    user: userId,
    number: number,
    status: "pending"
  });

  alert("Withdraw Request Sent!");
}
</script>

</body>
</html>
