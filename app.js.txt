let isSignUpMode = false;

// Run on page load
document.addEventListener("DOMContentLoaded", () => {
    // Set today's date in input field automatically
    document.getElementById('log-date').valueAsDate = new Date();
});

function toggleAuthMode() {
    isSignUpMode = !isSignUpMode;
    const title = document.getElementById("auth-title");
    const confirmPass = document.getElementById("confirm-password");
    const btn = document.getElementById("primary-auth-btn");
    const toggleText = document.getElementById("toggle-auth-text");
    
    document.getElementById("auth-message").innerText = "";

    if (isSignUpMode) {
        title.innerText = "Create Local Account";
        confirmPass.classList.remove("hidden");
        btn.innerText = "Register Credentials";
        toggleText.innerHTML = 'Already have credentials? <span onclick="toggleAuthMode()">Login</span>';
    } else {
        title.innerText = "Welcome Trader";
        confirmPass.classList.add("hidden");
        btn.innerText = "Login";
        toggleText.innerHTML = 'New here? <span onclick="toggleAuthMode()">Create local credentials</span>';
    }
}

function handleAuth() {
    const user = document.getElementById("username").value.trim();
    const pass = document.getElementById("password").value;
    const confirmPass = document.getElementById("confirm-password").value;
    const msg = document.getElementById("auth-message");

    if (!user || !pass) {
        msg.innerText = "Please fill in all layout fields.";
        return;
    }

    if (isSignUpMode) {
        if (pass !== confirmPass) {
            msg.innerText = "Passwords do not match.";
            return;
        }
        localStorage.setItem("journal_user", user);
        localStorage.setItem("journal_pass", pass);
        localStorage.setItem("trading_logs", JSON.stringify([])); // clear log structure
        msg.style.color = "#0ecb81";
        msg.innerText = "Registration complete! Switching to login...";
        setTimeout(() => { toggleAuthMode(); }, 1500);
    } else {
        const localUser = localStorage.getItem("journal_user");
        const localPass = localStorage.getItem("journal_pass");

        if (user === localUser && pass === localPass) {
            document.getElementById("auth-screen").classList.add("hidden");
            document.getElementById("dashboard-screen").classList.remove("hidden");
            renderLogs();
        } else {
            msg.innerText = "Invalid private credentials.";
        }
    }
}

function logout() {
    document.getElementById("dashboard-screen").classList.add("hidden");
    document.getElementById("auth-screen").classList.remove("hidden");
    document.getElementById("password").value = "";
}

function addLog(isGreen) {
    const dateInput = document.getElementById("log-date").value;
    const amountInput = parseFloat(document.getElementById("log-amount").value);
    const notesInput = document.getElementById("log-notes").value.trim();
    
    if (!dateInput || isNaN(amountInput)) {
        alert("Please enter a valid date and P&L target amount.");
        return;
    }

    // Ensure direction fits color choice
    let finalAmount = Math.abs(amountInput);
    if (!isGreen) {
        finalAmount = -finalAmount; 
    }

    const logs = JSON.parse(localStorage.getItem("trading_logs")) || [];
    
    const newLog = {
        id: Date.now(),
        date: dateInput,
        amount: finalAmount,
        isGreen: isGreen,
        notes: notesInput
    };

    logs.push(newLog);
    localStorage.setItem("trading_logs", JSON.stringify(logs));
    
    // Reset entry inputs
    document.getElementById("log-amount").value = "";
    document.getElementById("log-notes").value = "";
    
    renderLogs();
}

function deleteLog(id) {
    let logs = JSON.parse(localStorage.getItem("trading_logs")) || [];
    logs = logs.filter(log => log.id !== id);
    localStorage.setItem("trading_logs", JSON.stringify(logs));
    renderLogs();
}

function renderLogs() {
    const logs = JSON.parse(localStorage.getItem("trading_logs")) || [];
    const container = document.getElementById("logs-list");
    container.innerHTML = "";

    let totalPL = 0;
    let greenCount = 0;
    let redCount = 0;

    // Sort logs by date newest first
    logs.sort((a,b) => new Date(b.date) - new Date(a.date));

    logs.forEach(log => {
        totalPL += log.amount;
        if (log.isGreen) greenCount++; else redCount++;

        const logCard = document.createElement("div");
        logCard.className = `log-card ${log.isGreen ? 'green-day' : 'red-day'}`;
        
        logCard.innerHTML = `
            <div>
                <strong>${log.date}</strong> | 
                <span class="${log.isGreen ? 'text-green' : 'text-red'}">
                    ${log.amount >= 0 ? '+$' : '-$'}${Math.abs(log.amount).toFixed(2)}
                </span>
                <p style="margin: 5px 0 0 0; color: #848e9c; font-size: 13px;">${log.notes || 'No notes added.'}</p>
            </div>
            <button onclick="deleteLog(${log.id})" style="width:auto; margin:0; padding:4px 8px; font-size:11px; background:#f6465d; color:white;">X</button>
        `;
        container.appendChild(logCard);
    });

    // Update Top Analytics Card
    const totalEl = document.getElementById("total-pl");
    totalEl.innerText = (totalPL >= 0 ? '+$' : '-$') + Math.abs(totalPL).toFixed(2);
    totalEl.className = totalPL >= 0 ? "text-green" : "text-red";

    document.getElementById("green-days").innerText = greenCount;
    document.getElementById("red-days").innerText = redCount;
    
    const totalDays = greenCount + redCount;
    const rate = totalDays > 0 ? ((greenCount / totalDays) * 100).toFixed(0) : 0;
    document.getElementById("win-rate").innerText = `${rate}%`;
}