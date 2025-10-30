<script>
      // Latihan 1: Kalkulator
      const num1 = document.getElementById("num1");
      const num2 = document.getElementById("num2");
      const result = document.getElementById("result");

      document.getElementById("add").addEventListener("click", () => {
        const sum = parseFloat(num1.value) + parseFloat(num2.value);
        result.textContent = `Hasil: ${sum}`;
      });

      document.getElementById("subtract").addEventListener("click", () => {
        const diff = parseFloat(num1.value) - parseFloat(num2.value);
        result.textContent = `Hasil: ${diff}`;
      });

      document.getElementById("multiply").addEventListener("click", () => {
        const prod = parseFloat(num1.value) * parseFloat(num2.value);
        result.textContent = `Hasil: ${prod}`;
      });

      document.getElementById("divide").addEventListener("click", () => {
        const divisor = parseFloat(num2.value);
        if (divisor === 0) {
          result.textContent = "Error: Tidak bisa bagi nol";
        } else {
          const quot = parseFloat(num1.value) / divisor;
          result.textContent = `Hasil: ${quot}`;
        }
      });

      // Latihan 2: Daftar Belanja
      const itemInput = document.getElementById("itemInput");
      const addBtn = document.getElementById("addBtn");
      const itemList = document.getElementById("itemList");

      let items = JSON.parse(localStorage.getItem("shoppingList")) || [];
      renderList();

      addBtn.addEventListener("click", () => {
        const item = itemInput.value.trim();
        if (item) {
          items.push(item);
          saveToStorage();
          renderList();
          itemInput.value = "";
        }
      });

      function renderList() {
        itemList.innerHTML = "";
        items.forEach((item, index) => {
          const li = document.createElement("li");
          li.textContent = item;
          const deleteBtn = document.createElement("button");
          deleteBtn.textContent = "Hapus";
          deleteBtn.addEventListener("click", () => {
            items.splice(index, 1);
            saveToStorage();
            renderList();
          });
          li.appendChild(deleteBtn);
          itemList.appendChild(li);
        });
      }

      function saveToStorage() {
        localStorage.setItem("shoppingList", JSON.stringify(items));
      }

      // Latihan 3: Jam Digital & Kalender
      const clock = document.getElementById("clock1");
      const dateDiv = document.getElementById("date1");

      function updateTime() {
        const now = new Date();
        const hours = String(now.getHours()).padStart(2, "0");
        const minutes = String(now.getMinutes()).padStart(2, "0");
        const seconds = String(now.getSeconds()).padStart(2, "0");
        clock.textContent = `${hours}:${minutes}:${seconds}`;

        const days = [
          "Minggu",
          "Senin",
          "Selasa",
          "Rabu",
          "Kamis",
          "Jumat",
          "Sabtu",
        ];
        const months = [
          "Januari",
          "Februari",
          "Maret",
          "April",
          "Mei",
          "Juni",
          "Juli",
          "Agustus",
          "September",
          "Oktober",
          "November",
          "Desember",
        ];
        const day = days[now.getDay()];
        const date = now.getDate();
        const month = months[now.getMonth()];
        const year = now.getFullYear();
        dateDiv.textContent = `${day}, ${date} ${month} ${year}`;
      }

      setInterval(updateTime, 1000);
      updateTime(); // Initial call

      // Latihan 4: Quiz Interaktif
      const questions = [
        {
          question: "Apa singkatan JS?",
          options: [
            "A. JavaSimple",
            "B. JavaScript",
            "C. JustScript",
            "D. JumpScript",
          ],
          answer: "B",
        },
        {
          question: "Apa bahasa pemrograman untuk web?",
          options: ["A. Python", "B. Java", "C. HTML", "D. JavaScript"],
          answer: "D",
        },
        {
          question: "Apa fungsi console.log?",
          options: [
            "A. Menampilkan error",
            "B. Mencetak ke konsol",
            "C. Menjalankan kode",
            "D. Menyimpan data",
          ],
          answer: "B",
        },
        {
          question: "Apa itu variabel?",
          options: ["A. Fungsi", "B. Penyimpanan data", "C. Loop", "D. Array"],
          answer: "B",
        },
        {
          question: "Apa tag untuk heading di HTML?",
          options: ["A. <p>", "B. <div>", "C. <h1>", "D. <span>"],
          answer: "C",
        },
      ];

      let currentQuestion = 0;
      let score = 0;
      const questionEl = document.getElementById("question");
      const resultQuizEl = document.getElementById("resultQuiz");

      function loadQuestion() {
        if (currentQuestion < questions.length) {
          const q = questions[currentQuestion];
          questionEl.textContent = q.question;
          document.getElementById("optionA").textContent = q.options[0];
          document.getElementById("optionB").textContent = q.options[1];
          document.getElementById("optionC").textContent = q.options[2];
          document.getElementById("optionD").textContent = q.options[3];
        } else {
          document.querySelector("#quiz .options").style.display = "none";
          resultQuizEl.textContent = `Skor akhir: ${score}/${questions.length}`;
        }
      }

      document
        .getElementById("optionA")
        .addEventListener("click", () => checkAnswer("A"));
      document
        .getElementById("optionB")
        .addEventListener("click", () => checkAnswer("B"));
      document
        .getElementById("optionC")
        .addEventListener("click", () => checkAnswer("C"));
      document
        .getElementById("optionD")
        .addEventListener("click", () => checkAnswer("D"));

      function checkAnswer(selected) {
        if (selected === questions[currentQuestion].answer) {
          score++;
        }
        currentQuestion++;
        loadQuestion();
      }

      loadQuestion();
    </script>
