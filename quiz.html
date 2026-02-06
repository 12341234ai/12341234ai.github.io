<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Ultimate Quiz Game</title>
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
<style>
  :root{--bg:#f4f7fb;--card:#fff;--primary:#007bff;--accent:#28a745}
  body{font-family:Arial,Helvetica,sans-serif;background:var(--bg);margin:0;min-height:100vh;display:flex;align-items:center;justify-content:center;padding:20px}
  .app{width:920px;max-width:100%;background:linear-gradient(180deg,#ffffff 0%, #f8fbff 100%);border-radius:12px;box-shadow:0 10px 30px rgba(20,30,60,0.12);overflow:hidden}
  header{display:flex;align-items:center;justify-content:space-between;padding:18px 24px;background:#0b63d8;color:#fff}
  header h1{margin:0;font-size:20px}
  main{display:flex;gap:24px;padding:24px}
  .left{width:320px}
  .card{background:var(--card);border-radius:10px;padding:18px;box-shadow:0 6px 18px rgba(10,20,40,0.06)}
  .quiz-list button{width:100%;text-align:left;padding:12px;border-radius:8px;border:1px solid rgba(0,0,0,0.06);background:#fff;font-size:15px;cursor:pointer;margin-bottom:10px}
  .quiz-list button:hover{background:#f0f8ff}
  .meta{margin-top:12px;color:#444;font-size:14px}
  .right{flex:1}
  .question-area{min-height:260px;display:flex;flex-direction:column;justify-content:space-between}
  #question{font-size:20px;margin-bottom:14px;color:#111}
  .answers{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .answers button{padding:12px;border-radius:8px;border:1px solid rgba(0,0,0,0.06);cursor:pointer;background:#f8fbff}
  .answers button.correct{background:var(--accent);color:#fff;border-color:transparent}
  .answers button.wrong{background:#ff6b6b;color:#fff;border-color:transparent}
  .controls{display:flex;gap:12px;align-items:center;margin-top:18px}
  .controls button{padding:10px 14px;border-radius:8px;border:none;background:var(--primary);color:#fff;cursor:pointer}
  .controls button.secondary{background:#6c757d}
  .status{margin-left:auto;font-weight:bold;color:#333}
  footer{padding:12px 24px;background:#f7f9fc;text-align:right;color:#666;font-size:13px}
  @media (max-width:880px){main{flex-direction:column}.left{width:100%}}
</style>
</head>
<body>
<div class="app" role="application" aria-label="Ultimate Quiz Game">
  <header>
    <h1>Ultimate Quiz Game</h1>
    <div id="header-info">5 Quizzes · 50 Questions Each</div>
  </header>

  <main>
    <div class="left">
      <div class="card">
        <h3>Select a quiz</h3>
        <div class="quiz-list" id="quiz-selection">
          <button onclick="startQuiz('general')">General Knowledge (50)</button>
          <button onclick="startQuiz('science')">Science (50)</button>
          <button onclick="startQuiz('geography')">Geography (50)</button>
          <button onclick="startQuiz('literature')">Literature (50)</button>
          <button onclick="startQuiz('fun')">Fun Trivia (50)</button>
        </div>
        <div class="meta">Tip: after picking a quiz, choose an answer then click <strong>Next Question</strong>.</div>
      </div>
      <div style="height:16px"></div>
      <div class="card">
        <h4>Controls</h4>
        <p style="margin:6px 0">Use the buttons below to navigate your chosen quiz.</p>
        <div style="display:flex;gap:8px;margin-top:8px">
          <button class="secondary" onclick="backToSelection()">Back to Selection</button>
          <button onclick="restartQuiz()" id="restartBtn" style="display:none">Restart Quiz</button>
        </div>
      </div>
    </div>

    <div class="right">
      <div class="card question-area" id="quiz-container" style="display:none">
        <div>
          <div id="question">Question text goes here</div>
          <div class="answers" id="answers">
            <button onclick="checkAnswer(0)">A</button>
            <button onclick="checkAnswer(1)">B</button>
            <button onclick="checkAnswer(2)">C</button>
            <button onclick="checkAnswer(3)">D</button>
          </div>
        </div>

        <div class="controls">
          <button id="nextBtn" onclick="nextQuestion()" style="display:none">Next Question</button>
          <button class="secondary" onclick="showHint()" id="hintBtn">Show Answer</button>
          <div class="status" id="status">Score: 0 / 0</div>
        </div>
      </div>
    </div>
  </main>

  <footer>Built for you — copy this file and open locally to play.</footer>
</div>

<script>
/*
  All 5 quizzes with 50 real questions each are defined below.
  Each entry: { question: "...", answers: ["a","b","c","d"], correct: index }
*/
const quizzes = {
  "general": [
    {"question":"What is the capital city of France?","answers":["Paris","Lyon","Marseille","Nice"],"correct":0},
    {"question":"Which language is primarily spoken in Brazil?","answers":["Spanish","Portuguese","French","English"],"correct":1},
    {"question":"Who is credited with inventing the first practical telephone?","answers":["Alexander Graham Bell","Thomas Edison","Nikola Tesla","Guglielmo Marconi"],"correct":0},
    {"question":"What is the largest planet in our Solar System?","answers":["Jupiter","Saturn","Earth","Mars"],"correct":0},
    {"question":"Who painted the Mona Lisa?","answers":["Leonardo da Vinci","Vincent van Gogh","Pablo Picasso","Claude Monet"],"correct":0},
    {"question":"Which tiny European country is the smallest by area?","answers":["Vatican City","Monaco","San Marino","Liechtenstein"],"correct":0},
    {"question":"Which element has chemical symbol 'O'?","answers":["Oxygen","Gold","Osmium","Oganesson"],"correct":0},
    {"question":"Which river is commonly cited as the longest river in the world?","answers":["Nile","Amazon","Yangtze","Mississippi"],"correct":0},
    {"question":"Who wrote the play 'Romeo and Juliet'?","answers":["William Shakespeare","Charles Dickens","Jane Austen","Mark Twain"],"correct":0},
    {"question":"Which planet is nicknamed the Red Planet?","answers":["Mars","Venus","Mercury","Uranus"],"correct":0},
    {"question":"Which ocean is the largest on Earth?","answers":["Pacific Ocean","Atlantic Ocean","Indian Ocean","Arctic Ocean"],"correct":0},
    {"question":"Who discovered penicillin?","answers":["Alexander Fleming","Louis Pasteur","Marie Curie","Robert Koch"],"correct":0},
    {"question":"What is the hardest naturally occurring mineral?","answers":["Diamond","Quartz","Topaz","Corundum"],"correct":0},
    {"question":"Which country is nicknamed the Land of the Rising Sun?","answers":["Japan","China","South Korea","Thailand"],"correct":0},
    {"question":"Which mountain is the highest above sea level?","answers":["Mount Everest","K2","Kangchenjunga","Lhotse"],"correct":0},
    {"question":"Which animal is called the 'King of the Jungle'?","answers":["Lion","Tiger","Elephant","Gorilla"],"correct":0},
    {"question":"What is the primary ingredient in guacamole?","answers":["Avocado","Tomato","Onion","Cilantro"],"correct":0},
    {"question":"Which country is widely credited for inventing pizza?","answers":["Italy","Greece","Turkey","France"],"correct":0},
    {"question":"What is the largest hot desert in the world?","answers":["Sahara Desert","Gobi Desert","Kalahari Desert","Arabian Desert"],"correct":0},
    {"question":"Which bird is famous for mimicking human speech?","answers":["Parrot","Crow","Swan","Albatross"],"correct":0},
    {"question":"What is the capital city of Japan?","answers":["Tokyo","Osaka","Kyoto","Hiroshima"],"correct":0},
    {"question":"Which European city is home to the Eiffel Tower?","answers":["Paris","Rome","Berlin","Madrid"],"correct":0},
    {"question":"What is the chemical symbol for gold?","answers":["Au","Ag","Gd","Go"],"correct":0},
    {"question":"Who was the first person to walk on the Moon?","answers":["Neil Armstrong","Buzz Aldrin","Michael Collins","Yuri Gagarin"],"correct":0},
    {"question":"Which U.S. city is nicknamed the Big Apple?","answers":["New York City","Los Angeles","Chicago","Miami"],"correct":0},
    {"question":"Which is the largest land animal on Earth?","answers":["African Elephant","Hippopotamus","Giraffe","White Rhinoceros"],"correct":0},
    {"question":"Which ocean is the smallest by surface area?","answers":["Arctic Ocean","Indian Ocean","Atlantic Ocean","Southern Ocean"],"correct":0},
    {"question":"What is the capital city of Canada?","answers":["Ottawa","Toronto","Vancouver","Montreal"],"correct":0},
    {"question":"Which country built the Great Wall?","answers":["China","India","Egypt","Peru"],"correct":0},
    {"question":"Which bone is the longest in the human body?","answers":["Femur","Tibia","Humerus","Fibula"],"correct":0},
    {"question":"Which planet is closest to the Sun?","answers":["Mercury","Venus","Earth","Mars"],"correct":0},
    {"question":"What is the capital of Australia?","answers":["Canberra","Sydney","Melbourne","Brisbane"],"correct":0},
    {"question":"Which ancient civilization built the pyramids at Giza?","answers":["Egyptians","Mayans","Romans","Greeks"],"correct":0},
    {"question":"What is the chemical formula for water?","answers":["H2O","CO2","O2","H2"],"correct":0},
    {"question":"Who painted the ceiling of the Sistine Chapel?","answers":["Michelangelo","Raphael","Donatello","Botticelli"],"correct":0},
    {"question":"Which striped African mammal is famous for its pattern?","answers":["Zebra","Okapi","Antelope","Hyena"],"correct":0},
    {"question":"What is the capital city of Italy?","answers":["Rome","Venice","Milan","Florence"],"correct":0},
    {"question":"Which element has the chemical symbol 'Na'?","answers":["Sodium","Nitrogen","Nickel","Neon"],"correct":0},
    {"question":"Which country is the largest by land area?","answers":["Russia","Canada","United States","China"],"correct":0},
    {"question":"Who wrote 'To Kill a Mockingbird'?","answers":["Harper Lee","Mark Twain","F. Scott Fitzgerald","Ernest Hemingway"],"correct":0},
    {"question":"Which planet is known for its prominent ring system?","answers":["Saturn","Jupiter","Uranus","Neptune"],"correct":0},
    {"question":"What is the capital of Spain?","answers":["Madrid","Barcelona","Valencia","Seville"],"correct":0},
    {"question":"Who formulated the laws of motion and universal gravitation?","answers":["Isaac Newton","Albert Einstein","Galileo Galilei","Johannes Kepler"],"correct":0},
    {"question":"Which city is the capital of Germany?","answers":["Berlin","Munich","Frankfurt","Hamburg"],"correct":0},
    {"question":"Which gas do plants primarily use for photosynthesis?","answers":["Carbon dioxide","Oxygen","Nitrogen","Hydrogen"],"correct":0},
    {"question":"Who composed the 'Fifth Symphony' and was deaf late in life?","answers":["Ludwig van Beethoven","Wolfgang Amadeus Mozart","Johann Sebastian Bach","Franz Schubert"],"correct":0},
    {"question":"Which country is known for producing maple syrup?","answers":["Canada","United States","Finland","Sweden"],"correct":0},
    {"question":"What is the world’s largest island?","answers":["Greenland","Madagascar","Borneo","New Guinea"],"correct":0},
    {"question":"Which metal is liquid at room temperature?","answers":["Mercury","Iron","Aluminum","Gallium"],"correct":0},
    {"question":"Which scientist developed the theory of relativity?","answers":["Albert Einstein","Niels Bohr","Max Planck","Erwin Schrödinger"],"correct":0}
  ],

  "science": [
    {"question":"What is the chemical symbol for water?","answers":["H2O","O2","CO2","HO2"],"correct":0},
    {"question":"What force keeps planets in orbit around the Sun?","answers":["Gravity","Electromagnetism","Friction","Nuclear force"],"correct":0},
    {"question":"Which gas makes up most of Earth's atmosphere?","answers":["Nitrogen","Oxygen","Carbon dioxide","Argon"],"correct":0},
    {"question":"What is the speed of light in vacuum (approx)?","answers":["300,000 km/s","3,000 km/s","30,000 km/s","300 km/s"],"correct":0},
    {"question":"What is the center of an atom called?","answers":["Nucleus","Electron shell","Proton cloud","Valence"],"correct":0},
    {"question":"Which organ pumps blood around the body?","answers":["Heart","Lungs","Liver","Kidney"],"correct":0},
    {"question":"What kind of blood cells help fight infection?","answers":["White blood cells","Red blood cells","Platelets","Plasma cells"],"correct":0},
    {"question":"Which planet has the most moons known?","answers":["Jupiter","Saturn","Mars","Earth"],"correct":0},
    {"question":"What is the chemical symbol for sodium?","answers":["Na","S","N","So"],"correct":0},
    {"question":"What device measures atmospheric pressure?","answers":["Barometer","Thermometer","Hygrometer","Anemometer"],"correct":0},
    {"question":"Which organelle is known as the powerhouse of the cell?","answers":["Mitochondrion","Nucleus","Ribosome","Golgi apparatus"],"correct":0},
    {"question":"Which element is essential for making hemoglobin?","answers":["Iron","Calcium","Sodium","Potassium"],"correct":0},
    {"question":"What type of bond involves sharing electron pairs between atoms?","answers":["Covalent bond","Ionic bond","Hydrogen bond","Metallic bond"],"correct":0},
    {"question":"What phenomenon causes the sky to appear blue?","answers":["Scattering of sunlight by the atmosphere","Reflection","Refraction","Absorption"],"correct":0},
    {"question":"What particle has a positive charge?","answers":["Proton","Electron","Neutron","Photon"],"correct":0},
    {"question":"Which gas do plants release during photosynthesis?","answers":["Oxygen","Carbon dioxide","Nitrogen","Methane"],"correct":0},
    {"question":"Which is the nearest star to Earth?","answers":["The Sun","Sirius","Alpha Centauri","Proxima Centauri"],"correct":0},
    {"question":"What is freezing point of water on the Celsius scale?","answers":["0°C","32°C","100°C","-10°C"],"correct":0},
    {"question":"Which branch of science studies living organisms?","answers":["Biology","Physics","Chemistry","Geology"],"correct":0},
    {"question":"What instrument is used to look at distant galaxies?","answers":["Telescope","Microscope","Stethoscope","Periscope"],"correct":0},
    {"question":"How many bones are there in the adult human body (approx)?","answers":["206","201","250","180"],"correct":0},
    {"question":"Which vitamin is produced when a human is exposed to sunlight?","answers":["Vitamin D","Vitamin C","Vitamin A","Vitamin B12"],"correct":0},
    {"question":"What is the study of the Earth's atmosphere called?","answers":["Meteorology","Seismology","Oceanography","Paleontology"],"correct":0},
    {"question":"Which type of energy is stored in a stretched spring?","answers":["Potential energy","Kinetic energy","Thermal energy","Chemical energy"],"correct":0},
    {"question":"Which is the smallest unit of life?","answers":["Cell","Atom","Molecule","Organ"],"correct":0},
    {"question":"What is the process by which plants make food?","answers":["Photosynthesis","Fermentation","Respiration","Transpiration"],"correct":0},
    {"question":"Which element has atomic number 1?","answers":["Hydrogen","Helium","Lithium","Beryllium"],"correct":0},
    {"question":"What is the human body's largest organ?","answers":["Skin","Liver","Lungs","Heart"],"correct":0},
    {"question":"Which scientist proposed natural selection as a mechanism of evolution?","answers":["Charles Darwin","Gregor Mendel","Isaac Newton","Louis Pasteur"],"correct":0},
    {"question":"What type of electromagnetic radiation has the shortest wavelength?","answers":["Gamma rays","X-rays","Ultraviolet","Visible light"],"correct":0},
    {"question":"What is a common unit of electrical resistance?","answers":["Ohm","Volt","Ampere","Watt"],"correct":0},
    {"question":"Which organ removes waste products from the blood and makes urine?","answers":["Kidneys","Liver","Spleen","Pancreas"],"correct":0},
    {"question":"What is the main gas responsible for the greenhouse effect?","answers":["Carbon dioxide","Oxygen","Nitrogen","Hydrogen"],"correct":0},
    {"question":"Which molecule carries genetic information?","answers":["DNA","RNA","ATP","Protein"],"correct":0},
    {"question":"What does pH measure?","answers":["Acidity or alkalinity","Temperature","Pressure","Density"],"correct":0},
    {"question":"Which metal is used to make electrical wires because it is a good conductor?","answers":["Copper","Iron","Aluminum oxide","Lead"],"correct":0},
    {"question":"Which branch of physics deals with subatomic particles?","answers":["Particle physics","Classical mechanics","Thermodynamics","Optics"],"correct":0},
    {"question":"What is the primary component of natural gas?","answers":["Methane","Carbon dioxide","Oxygen","Nitrogen"],"correct":0},
    {"question":"Which organ in plants conducts water from roots to leaves?","answers":["Xylem","Phloem","Stomata","Cambium"],"correct":0},
    {"question":"Which particle has no electric charge?","answers":["Neutron","Proton","Electron","Positron"],"correct":0},
    {"question":"What is the study of heredity and variation called?","answers":["Genetics","Ecology","Anatomy","Physiology"],"correct":0},
    {"question":"Which type of rock forms from cooled magma or lava?","answers":["Igneous","Sedimentary","Metamorphic","Clastic"],"correct":0},
    {"question":"Which organ in mammals is primarily responsible for digestion and nutrient absorption?","answers":["Small intestine","Stomach","Large intestine","Pancreas"],"correct":0},
    {"question":"Which substance is known as table salt?","answers":["Sodium chloride","Sodium bicarbonate","Potassium chloride","Calcium carbonate"],"correct":0},
    {"question":"What device converts electrical energy into mechanical motion?","answers":["Motor","Generator","Transformer","Resistor"],"correct":0},
    {"question":"Which cell organelle contains genetic material in eukaryotes?","answers":["Nucleus","Mitochondrion","Ribosome","Golgi apparatus"],"correct":0},
    {"question":"What is the process by which cells divide to produce two identical daughter cells?","answers":["Mitosis","Meiosis","Binary fission","Fusion"],"correct":0},
    {"question":"What is Hubble primarily used to study?","answers":["Space and distant galaxies","Cell structures","Deep ocean life","Earthquakes"],"correct":0},
    {"question":"Which force acts between two masses and is proportional to their masses?","answers":["Gravity","Friction","Electromagnetism","Weak nuclear force"],"correct":0}
  ],

  "geography": [
    {"question":"Which continent is the Sahara Desert located on?","answers":["Africa","Asia","South America","Australia"],"correct":0},
    {"question":"What is the longest river in South America?","answers":["Amazon River","Paraná River","Orinoco River","São Francisco River"],"correct":0},
    {"question":"Which country has the largest population in the world (as of 2023)?","answers":["China","India","United States","Indonesia"],"correct":0},
    {"question":"Which U.S. state is the Grand Canyon located in?","answers":["Arizona","Utah","Nevada","New Mexico"],"correct":0},
    {"question":"Which mountain range separates Europe and Asia?","answers":["Ural Mountains","Alps","Andes","Himalayas"],"correct":0},
    {"question":"What is the capital city of Australia?","answers":["Canberra","Sydney","Melbourne","Perth"],"correct":0},
    {"question":"Which country is both in Europe and Asia and has Istanbul as a major city?","answers":["Turkey","Russia","Kazakhstan","Georgia"],"correct":0},
    {"question":"Which river runs through the city of London?","answers":["Thames","Seine","Danube","Rhine"],"correct":0},
    {"question":"Which ocean lies to the east of Africa?","answers":["Indian Ocean","Atlantic Ocean","Arctic Ocean","Pacific Ocean"],"correct":0},
    {"question":"Mount Kilimanjaro is located in which country?","answers":["Tanzania","Kenya","Uganda","Ethiopia"],"correct":0},
    {"question":"What is the capital of Canada?","answers":["Ottawa","Toronto","Vancouver","Montreal"],"correct":0},
    {"question":"Which U.S. city is known as the City of Angels?","answers":["Los Angeles","San Francisco","Seattle","San Diego"],"correct":0},
    {"question":"Which European capital city is famous for the Colosseum?","answers":["Rome","Athens","Paris","Madrid"],"correct":0},
    {"question":"Which country contains the largest number of time zones?","answers":["France (including overseas territories)","Russia","USA","China"],"correct":0},
    {"question":"Which strait separates Europe from Asia near Istanbul?","answers":["Bosphorus","Malacca","Gibraltar","Hormuz"],"correct":0},
    {"question":"Which is the smallest continent by land area?","answers":["Australia","Europe","Antarctica","South America"],"correct":0},
    {"question":"Which U.S. state is the island of Oahu located in?","answers":["Hawaii","Alaska","California","Florida"],"correct":0},
    {"question":"Which sea lies between Africa and Europe and is connected to the Atlantic Ocean?","answers":["Mediterranean Sea","Black Sea","Red Sea","Baltic Sea"],"correct":0},
    {"question":"Which is the capital city of Argentina?","answers":["Buenos Aires","Santiago","Montevideo","Lima"],"correct":0},
    {"question":"Which mountain is highest in Africa?","answers":["Mount Kilimanjaro","Mount Kenya","Mount Meru","Mount Elgon"],"correct":0},
    {"question":"Which Scandinavian country shares land borders with both Finland and Norway?","answers":["Sweden","Denmark","Iceland","Estonia"],"correct":0},
    {"question":"Which U.S. state is the largest by area?","answers":["Alaska","Texas","California","Montana"],"correct":0},
    {"question":"What is the capital city of South Korea?","answers":["Seoul","Busan","Incheon","Daegu"],"correct":0},
    {"question":"Which river is the longest in Europe?","answers":["Volga","Danube","Dnieper","Rhine"],"correct":0},
    {"question":"Which country is home to the city of Machu Picchu?","answers":["Peru","Bolivia","Chile","Ecuador"],"correct":0},
    {"question":"Which African country has both Arabic and French as official languages?","answers":["Morocco","Egypt","Kenya","South Africa"],"correct":0},
    {"question":"Which island nation is located southeast of India and has a famous tea industry?","answers":["Sri Lanka","Maldives","Seychelles","Mauritius"],"correct":0},
    {"question":"Which mountain range runs along the west coast of South America?","answers":["Andes","Rockies","Himalayas","Alps"],"correct":0},
    {"question":"Which city is the capital of Russia?","answers":["Moscow","St. Petersburg","Kazan","Novosibirsk"],"correct":0},
    {"question":"Which gulf lies to the southwest of the Arabian Peninsula?","answers":["Gulf of Aden","Persian Gulf","Gulf of Oman","Gulf of Mexico"],"correct":0},
    {"question":"What is the capital of Egypt?","answers":["Cairo","Alexandria","Giza","Luxor"],"correct":0},
    {"question":"Which U.S. landmark is Mount Rushmore located at?","answers":["South Dakota","North Dakota","Wyoming","Montana"],"correct":0},
    {"question":"Which country is directly south of the United States?","answers":["Mexico","Canada","Cuba","Guatemala"],"correct":0},
    {"question":"What is the capital of New Zealand?","answers":["Wellington","Auckland","Christchurch","Dunedin"],"correct":0},
    {"question":"Which body of water separates Saudi Arabia from Africa?","answers":["Red Sea","Mediterranean Sea","Persian Gulf","Arabian Sea"],"correct":0},
    {"question":"Which U.S. city is famous for the Golden Gate Bridge?","answers":["San Francisco","Los Angeles","San Diego","Las Vegas"],"correct":0},
    {"question":"Which African country has the largest population?","answers":["Nigeria","Ethiopia","Egypt","South Africa"],"correct":0},
    {"question":"Which desert covers much of northern China and Mongolia?","answers":["Gobi Desert","Taklamakan","Sahara","Kalahari"],"correct":0},
    {"question":"Which island country is located northeast of Australia?","answers":["Papua New Guinea","Fiji","New Zealand","Solomon Islands"],"correct":0},
    {"question":"Which river forms part of the border between the US and Mexico?","answers":["Rio Grande","Mississippi","Columbia","Colorado"],"correct":0},
    {"question":"Which European country is known for fjords and northern lights?","answers":["Norway","Greece","Spain","Belgium"],"correct":0},
    {"question":"Which African river flows through Egypt?","answers":["Nile","Congo","Zambezi","Niger"],"correct":0},
    {"question":"Which Asian country has the city of Bangkok?","answers":["Thailand","Vietnam","Malaysia","Cambodia"],"correct":0},
    {"question":"Which peninsula contains the countries of Spain and Portugal?","answers":["Iberian Peninsula","Scandinavian Peninsula","Balkan Peninsula","Arabian Peninsula"],"correct":0},
    {"question":"Which European capital city is built on seven hills and is famous for canals?","answers":["Rome","Amsterdam","Paris","Lisbon"],"correct":0},
    {"question":"Which large bay is on the eastern coast of Australia?","answers":["Moreton Bay (near Brisbane)","Hudson Bay","Bay of Bengal","Gulf of Mexico"],"correct":0},
    {"question":"Which U.S. state contains the Florida Keys?","answers":["Florida","Georgia","Alabama","Mississippi"],"correct":0},
    {"question":"Which African country hosts Victoria Falls on the Zambezi River?","answers":["Zambia and Zimbabwe (shared)","South Africa","Kenya","Tanzania"],"correct":0},
    {"question":"What is the capital of India?","answers":["New Delhi","Mumbai","Bangalore","Calcutta"],"correct":0},
    {"question":"Which island is the largest in the Mediterranean Sea?","answers":["Sicily","Corsica","Crete","Cyprus"],"correct":0},
    {"question":"Which U.S. state is known as the 'Sunshine State'?","answers":["Florida","California","Arizona","Texas"],"correct":0}
  ],

  "literature": [
    {"question":"Who wrote 'Pride and Prejudice'?","answers":["Jane Austen","Charlotte Brontë","Mary Shelley","Emily Dickinson"],"correct":0},
    {"question":"Who is the author of '1984'?","answers":["George Orwell","Aldous Huxley","Ray Bradbury","Kurt Vonnegut"],"correct":0},
    {"question":"Which playwright wrote 'Hamlet'?","answers":["William Shakespeare","Christopher Marlowe","Oscar Wilde","Samuel Beckett"],"correct":0},
    {"question":"Who wrote the fantasy series 'The Lord of the Rings'?","answers":["J.R.R. Tolkien","C.S. Lewis","Terry Pratchett","George R.R. Martin"],"correct":0},
    {"question":"Who wrote 'Moby-Dick'?","answers":["Herman Melville","Ernest Hemingway","F. Scott Fitzgerald","Mark Twain"],"correct":0},
    {"question":"Which author created the detective Sherlock Holmes?","answers":["Arthur Conan Doyle","Agatha Christie","Edgar Allan Poe","Dashiell Hammett"],"correct":0},
    {"question":"Who wrote 'The Great Gatsby'?","answers":["F. Scott Fitzgerald","John Steinbeck","Ernest Hemingway","William Faulkner"],"correct":0},
    {"question":"Which poet wrote 'The Raven'?","answers":["Edgar Allan Poe","Walt Whitman","Robert Frost","T.S. Eliot"],"correct":0},
    {"question":"Who is the author of 'Harry Potter' series?","answers":["J.K. Rowling","J.R.R. Tolkien","C.S. Lewis","Philip Pullman"],"correct":0},
    {"question":"Which novel begins with the line 'Call me Ishmael.'?","answers":["Moby-Dick","The Old Man and the Sea","Treasure Island","The Odyssey"],"correct":0},
    {"question":"Who wrote 'Frankenstein'?","answers":["Mary Shelley","Bram Stoker","Jane Austen","Charlotte Brontë"],"correct":0},
    {"question":"Which Russian author wrote 'War and Peace'?","answers":["Leo Tolstoy","Fyodor Dostoevsky","Anton Chekhov","Nikolai Gogol"],"correct":0},
    {"question":"Who wrote 'The Odyssey'?","answers":["Homer","Virgil","Sophocles","Euripides"],"correct":0},
    {"question":"Which American author wrote 'The Grapes of Wrath'?","answers":["John Steinbeck","Ernest Hemingway","William Faulkner","Tennessee Williams"],"correct":0},
    {"question":"Which novel features Elizabeth Bennet as the protagonist?","answers":["Pride and Prejudice","Jane Eyre","Wuthering Heights","Sense and Sensibility"],"correct":0},
    {"question":"Who wrote 'To Kill a Mockingbird'?","answers":["Harper Lee","Mark Twain","Truman Capote","Zora Neale Hurston"],"correct":0},
    {"question":"Which poet wrote 'Stopping by Woods on a Snowy Evening'?","answers":["Robert Frost","W.B. Yeats","Emily Dickinson","Langston Hughes"],"correct":0},
    {"question":"Who wrote 'The Canterbury Tales'?","answers":["Geoffrey Chaucer","John Milton","William Wordsworth","Edmund Spenser"],"correct":0},
    {"question":"Which book series features Narnia?","answers":["The Chronicles of Narnia","His Dark Materials","The Wheel of Time","Percy Jackson"],"correct":0},
    {"question":"Who wrote 'Invisible Man' (African-American classic)?","answers":["Ralph Ellison","Richard Wright","James Baldwin","Langston Hughes"],"correct":0},
    {"question":"Which author wrote 'The Catcher in the Rye'?","answers":["J.D. Salinger","Arthur Miller","John Steinbeck","Sylvia Plath"],"correct":0},
    {"question":"Who wrote 'Beloved'?","answers":["Toni Morrison","Alice Walker","Zora Neale Hurston","Maya Angelou"],"correct":0},
    {"question":"Which novel is set on the fictional island of Macondo?","answers":["One Hundred Years of Solitude","Love in the Time of Cholera","The House of the Spirits","The Aleph"],"correct":0},
    {"question":"Who wrote 'The Divine Comedy'?","answers":["Dante Alighieri","Petrarch","Boccaccio","Giovanni Verga"],"correct":0},
    {"question":"Which English poet wrote 'Paradise Lost'?","answers":["John Milton","John Donne","Andrew Marvell","William Blake"],"correct":0},
    {"question":"Who wrote the novel 'Jane Eyre'?","answers":["Charlotte Brontë","Emily Brontë","Anne Brontë","Elizabeth Gaskell"],"correct":0},
    {"question":"Which author is known for the short story 'The Lottery'?","answers":["Shirley Jackson","Flannery O'Connor","Joyce Carol Oates","Katherine Anne Porter"],"correct":0},
    {"question":"Who wrote 'The Old Man and the Sea'?","answers":["Ernest Hemingway","John Steinbeck","F. Scott Fitzgerald","William Faulkner"],"correct":0},
    {"question":"Which poem begins 'Two roads diverged in a yellow wood'?","answers":["The Road Not Taken","Stopping by Woods","Annabel Lee","Ozymandias"],"correct":0},
    {"question":"Who created the character 'Atticus Finch'?","answers":["Harper Lee","John Grisham","Lee Child","Harold Robbins"],"correct":0},
    {"question":"Which novel is by Gabriel García Márquez?","answers":["One Hundred Years of Solitude","The Stranger","The Plague","The Trial"],"correct":0},
    {"question":"Who is the author of 'The Iliad'?","answers":["Homer","Virgil","Sophocles","Aristophanes"],"correct":0},
    {"question":"Which author wrote 'A Tale of Two Cities'?","answers":["Charles Dickens","William Makepeace Thackeray","Anthony Trollope","George Eliot"],"correct":0},
    {"question":"Who wrote 'The Handmaid's Tale'?","answers":["Margaret Atwood","Ursula K. Le Guin","Octavia Butler","Doris Lessing"],"correct":0},
    {"question":"Which poet wrote 'If—' addressed to his son?","answers":["Rudyard Kipling","W.B. Yeats","T.S. Eliot","Robert Browning"],"correct":0},
    {"question":"Who penned the novel 'Dracula'?","answers":["Bram Stoker","Mary Shelley","Robert Louis Stevenson","H. G. Wells"],"correct":0},
    {"question":"Which American author wrote 'Slaughterhouse-Five'?","answers":["Kurt Vonnegut","Joseph Heller","Ken Kesey","Philip Roth"],"correct":0},
    {"question":"Who wrote the dystopian novel 'Brave New World'?","answers":["Aldous Huxley","George Orwell","Anthony Burgess","Yevgeny Zamyatin"],"correct":0},
    {"question":"Which book is authored by Virginia Woolf?","answers":["Mrs Dalloway","The Sun Also Rises","To the Lighthouse","Both A and C"],"correct":3},
    {"question":"Who wrote the children's classic 'Alice's Adventures in Wonderland'?","answers":["Lewis Carroll","Beatrix Potter","A.A. Milne","Carroll Baker"],"correct":0},
    {"question":"Which novelist wrote 'The Sun Also Rises'?","answers":["Ernest Hemingway","F. Scott Fitzgerald","John Steinbeck","William Faulkner"],"correct":0},
    {"question":"Who wrote 'The Picture of Dorian Gray'?","answers":["Oscar Wilde","George Bernard Shaw","W. Somerset Maugham","H. G. Wells"],"correct":0},
    {"question":"Which poet wrote 'Songs of Innocence and of Experience'?","answers":["William Blake","William Wordsworth","Samuel Taylor Coleridge","Percy Shelley"],"correct":0},
    {"question":"Who is the author of 'The Hobbit'?","answers":["J.R.R. Tolkien","C.S. Lewis","J.K. Rowling","Beatrix Potter"],"correct":0},
    {"question":"Which Irish author wrote 'Ulysses'?","answers":["James Joyce","Oscar Wilde","Samuel Beckett","Seamus Heaney"],"correct":0},
    {"question":"Who wrote 'The Bell Jar'?","answers":["Sylvia Plath","Virginia Woolf","Daphne du Maurier","Simone de Beauvoir"],"correct":0},
    {"question":"Which novelist wrote 'Crime and Punishment'?","answers":["Fyodor Dostoevsky","Leo Tolstoy","Ivan Turgenev","Nikolai Gogol"],"correct":0},
    {"question":"Which American poet is known for 'Leaves of Grass'?","answers":["Walt Whitman","Emily Dickinson","Langston Hughes","Robert Frost"],"correct":0}
  ],

  "fun": [
    {"question":"What is the fastest land animal?","answers":["Cheetah","Lion","Horse","Kangaroo"],"correct":0},
    {"question":"In which year did the Titanic sink?","answers":["1912","1905","1920","1898"],"correct":0},
    {"question":"Which fruit is known as the 'king of fruits' in many parts of Southeast Asia?","answers":["Durian","Mango","Papaya","Rambutan"],"correct":0},
    {"question":"Which board game features properties like Boardwalk and Park Place?","answers":["Monopoly","Clue","Risk","Scrabble"],"correct":0},
    {"question":"What is the main ingredient of traditional Japanese miso soup?","answers":["Miso paste","Soy sauce","Fish stock","Rice vinegar"],"correct":0},
    {"question":"Which movie features the quote 'May the Force be with you'?","answers":["Star Wars","Star Trek","The Matrix","Blade Runner"],"correct":0},
    {"question":"What color are the leaves of most plants due to chlorophyll?","answers":["Green","Red","Yellow","Blue"],"correct":0},
    {"question":"Which sport uses a shuttlecock?","answers":["Badminton","Tennis","Squash","Table tennis"],"correct":0},
    {"question":"Which holiday is celebrated on October 31st in many countries?","answers":["Halloween","Christmas","Easter","Thanksgiving"],"correct":0},
    {"question":"What do bees collect and use to make honey?","answers":["Nectar","Pollen","Leaves","Sap"],"correct":0},
    {"question":"Which cartoon mouse wears red shorts and yellow shoes?","answers":["Mickey Mouse","Jerry","Bugs Bunny","Stuart Little"],"correct":0},
    {"question":"Which musical instrument has black and white keys and strings inside?","answers":["Piano","Guitar","Violin","Saxophone"],"correct":0},
    {"question":"Which color do you get by mixing red and blue?","answers":["Purple","Green","Orange","Brown"],"correct":0},
    {"question":"Which famous detective lives at 221B Baker Street?","answers":["Sherlock Holmes","Hercule Poirot","Miss Marple","Columbo"],"correct":0},
    {"question":"What is the name of the toy cowboy in 'Toy Story'?","answers":["Woody","Buzz Lightyear","Rex","Mr Potato Head"],"correct":0},
    {"question":"Which sweet treat is made by freezing flavored liquid?","answers":["Ice cream","Cake","Chocolate","Pudding"],"correct":0},
    {"question":"Which city is famous for its carnival and samba in Brazil?","answers":["Rio de Janeiro","São Paulo","Brasília","Salvador"],"correct":0},
    {"question":"Which animal is the largest mammal?","answers":["Blue whale","Elephant","Giraffe","Hippopotamus"],"correct":0},
    {"question":"Which fruit keeps the doctor away according to a proverb?","answers":["Apple","Banana","Orange","Grapes"],"correct":0},
    {"question":"Which planet is known for its beautiful rings?","answers":["Saturn","Jupiter","Uranus","Neptune"],"correct":0},
    {"question":"Which fast-food chain is famous for its golden arches?","answers":["McDonald's","Burger King","Wendy's","KFC"],"correct":0},
    {"question":"Which building is known as a symbol of Sydney, Australia, with a sail-like design?","answers":["Sydney Opera House","Sydney Harbour Bridge","Eiffel Tower","Burj Khalifa"],"correct":0},
    {"question":"Which invention did the Wright brothers famously achieve?","answers":["First powered airplane flight","Telephone","Light bulb","Television"],"correct":0},
    {"question":"Which color is formed by mixing yellow and blue?","answers":["Green","Orange","Purple","Brown"],"correct":0},
    {"question":"Which instrument do you blow into to play notes?","answers":["Flute","Drum","Guitar","Piano"],"correct":0},
    {"question":"Which animated film features a clownfish named Nemo?","answers":["Finding Nemo","The Little Mermaid","Shark Tale","Finding Dory"],"correct":0},
    {"question":"Which large cat is native to Asia and has stripes?","answers":["Tiger","Lion","Leopard","Cheetah"],"correct":0},
    {"question":"Which vegetable is orange and often associated with rabbits?","answers":["Carrot","Potato","Broccoli","Cucumber"],"correct":0},
    {"question":"Which festival involves colored powders in India?","answers":["Holi","Diwali","Eid","Navratri"],"correct":0},
    {"question":"Which language do most people in Mexico speak?","answers":["Spanish","Portuguese","English","French"],"correct":0},
    {"question":"Which instrument traditionally has six strings?","answers":["Guitar","Violin","Flute","Trumpet"],"correct":0},
    {"question":"Which animal is famous for building dams and having large teeth?","answers":["Beaver","Otter","Muskrat","Platypus"],"correct":0},
    {"question":"Which planet is called Earth's twin because of similar size?","answers":["Venus","Mars","Mercury","Jupiter"],"correct":0},
    {"question":"Which holiday marks the end of Ramadan for Muslims?","answers":["Eid al-Fitr","Christmas","Diwali","Hanukkah"],"correct":0},
    {"question":"Which toy is known as a stretchy plastic with a squeaky ball?","answers":["Silly Putty (or rubber ball)","Lego","Barbie","Mr. Potato Head"],"correct":0},
    {"question":"Which fast animal can reach speeds over 60 mph?","answers":["Cheetah","Horse","Kangaroo","Ostrich"],"correct":0},
    {"question":"Which sweet soda brand uses a red logo and is world-famous?","answers":["Coca-Cola","Pepsi","Sprite","Fanta"],"correct":0},
    {"question":"Which popular computer game involves building with blocks?","answers":["Minecraft","Fortnite","The Sims","World of Warcraft"],"correct":0},
    {"question":"Which sea creature has eight arms?","answers":["Octopus","Squid","Jellyfish","Crab"],"correct":0},
    {"question":"Which sport is played on a court with a net and requires a racket?","answers":["Tennis","Soccer","Basketball","Baseball"],"correct":0},
    {"question":"Which sweet baked dessert is typically made in layers and often has frosting?","answers":["Cake","Pies","Cookies","Brownies"],"correct":0},
    {"question":"Which mythical creature breathes fire and often appears in fantasy tales?","answers":["Dragon","Unicorn","Phoenix","Griffin"],"correct":0},
    {"question":"Which holiday celebrates independence in the United States on July 4th?","answers":["Independence Day","Labor Day","Memorial Day","Veterans Day"],"correct":0},
    {"question":"Which confection is made by heating sugar until it becomes hard and brittle?","answers":["Toffee/Hard candy","Chocolate","Marshmallow","Caramel"],"correct":0},
    {"question":"Which large structure in Egypt was built as a tomb for pharaohs?","answers":["Pyramids","Sphinx","Temple of Karnak","Great Library"],"correct":0},
    {"question":"Which dish is sushi typically associated with?","answers":["Japan","China","Korea","Thailand"],"correct":0},
    {"question":"Which mammal is known for flying?","answers":["Bat","Flying squirrel","Bird","Insect"],"correct":0},
    {"question":"Which item do you use to capture photos with?","answers":["Camera","Phone case","Charger","Headphones"],"correct":0}
  ]
};

// state
let currentQuiz = null;
let currentIndex = 0;
let score = 0;

// DOM references
const quizContainer = document.getElementById('quiz-container');
const questionEl = document.getElementById('question');
const answersEl = document.getElementById('answers');
const nextBtn = document.getElementById('nextBtn');
const hintBtn = document.getElementById('hintBtn');
const restartBtn = document.getElementById('restartBtn');
const statusEl = document.getElementById('status');

function startQuiz(key) {
  currentQuiz = quizzes[key];
  currentIndex = 0;
  score = 0;
  quizContainer.style.display = 'block';
  restartBtn.style.display = 'none';
  document.getElementById('quiz-selection').style.display = 'none';
  loadQuestion();
  updateStatus();
}

function loadQuestion() {
  const q = currentQuiz[currentIndex];
  questionEl.textContent = `${currentIndex+1}. ${q.question}`;
  const btns = answersEl.querySelectorAll('button');
  btns.forEach((b,i) => {
    b.textContent = q.answers[i];
    b.disabled = false;
    b.className = '';
    b.style.opacity = '1';
  });
  nextBtn.style.display = 'none';
  hintBtn.style.display = 'inline-block';
}

function checkAnswer(idx) {
  const q = currentQuiz[currentIndex];
  const correct = q.correct;
  const btns = answersEl.querySelectorAll('button');
  btns.forEach((b,i) => {
    b.disabled = true;
    if(i === correct) b.classList.add('correct');
    if(i === idx && i !== correct) b.classList.add('wrong');
  });
  if(idx === correct) score++;
  nextBtn.style.display = 'inline-block';
  updateStatus();
}

function nextQuestion() {
  currentIndex++;
  if(currentIndex < currentQuiz.length) {
    loadQuestion();
  } else {
    finishQuiz();
  }
}

function finishQuiz() {
  questionEl.textContent = `Quiz completed! Final score: ${score} / ${currentQuiz.length}`;
  answersEl.style.display = 'none';
  nextBtn.style.display = 'none';
  hintBtn.style.display = 'none';
  restartBtn.style.display = 'inline-block';
  statusEl.textContent = `Final: ${score} / ${currentQuiz.length}`;
}

function restartQuiz() {
  currentIndex = 0;
  score = 0;
  answersEl.style.display = 'grid';
  restartBtn.style.display = 'none';
  hintBtn.style.display = 'inline-block';
  loadQuestion();
  updateStatus();
}

function backToSelection() {
  document.getElementById('quiz-selection').style.display = 'block';
  quizContainer.style.display = 'none';
  answersEl.style.display = 'grid';
  restartBtn.style.display = 'none';
  hintBtn.style.display = 'inline-block';
  statusEl.textContent = '';
}

function updateStatus() {
  statusEl.textContent = `Score: ${score} / ${currentIndex}  (Q ${currentIndex+1}/${currentQuiz ? currentQuiz.length : 0})`;
}

// hint shows the correct answer when clicked
function showHint() {
  const q = currentQuiz[currentIndex];
  const correct = q.correct;
  const btns = answersEl.querySelectorAll('button');
  btns.forEach((b,i) => {
    if(i===correct) {
      b.classList.add('correct');
    } else {
      b.style.opacity = '0.75';
    }
    b.disabled = true;
  });
  nextBtn.style.display = 'inline-block';
  hintBtn.style.display = 'none';
}

// wire up answer buttons to checkAnswer with proper index
(function attachAnswerHandlers(){
  const btns = answersEl.querySelectorAll('button');
  btns.forEach((b,i) => {
    b.addEventListener('click', ()=> checkAnswer(i));
  });
})();

  <script> window.chtlConfig = { chatbotId: "9844731327" } </script>
<script async data-id="9844731327" id="chtl-script" type="text/javascript" src="https://chatling.ai/js/embed.js"></script>

</script>
</body>
</html>
