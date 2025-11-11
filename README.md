<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>A Mystical Garden Gathering</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Use Inter and Cormorant Garamond fonts -->
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;700&family=Inter:wght@300;400;600&display=swap');
        
        /* Custom styles to enhance the mystical, soft pink/white theme */
        .font-elegant {
            font-family: 'Cormorant Garamond', serif;
        }
        .font-body {
            font-family: 'Inter', sans-serif;
        }
        .shadow-soft {
            box-shadow: 0 10px 30px rgba(255, 192, 203, 0.4); /* Pink shadow */
        }
        .bg-pink-mist {
             background-color: #FDF4F6; /* Very light, soft pink/white */
        }
        .submit-button {
            transition: all 0.3s ease;
        }
        .submit-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(236, 72, 153, 0.5); /* Stronger pink hover shadow */
        }
        .error-message {
            transition: opacity 0.3s;
        }
    </style>
</head>
<body class="bg-pink-50 min-h-screen p-4 font-body flex items-center justify-center">

    <div class="w-full max-w-xl bg-white p-8 md:p-12 rounded-3xl shadow-soft border border-pink-100">

        <!-- Header: Mystical Garden Theme -->
        <header class="text-center mb-10">
            <p class="text-lg font-body text-pink-400 mb-2 tracking-widest uppercase">You Are Invited To</p>
            <h1 class="text-6xl md:text-7xl font-elegant font-light text-pink-600 leading-none">
                Daniella's 18th Birthday
            </h1>
            <h2 class="text-xl font-elegant font-light text-gray-500 mt-4">
                A Midsummer Night's Gathering
            </h2>
        </header>

        <!-- Main Content Area: Lookup or Form -->
        <div id="rsvp-container">
            
            <!-- 1. Guest Name Lookup Section (Default View) -->
            <div id="lookupSection" class="space-y-6">
                <p class="text-center text-gray-600 font-elegant text-lg">
                    Please enter the full name on your invitation to begin your RSVP.
                </p>
                <div>
                    <label for="lookupName" class="block text-sm font-medium text-pink-500 mb-2">Full Name on Invitation</label>
                    <input type="text" id="lookupName" required
                        placeholder="E.g., Kurt Zipagan"
                        class="w-full p-3 border border-pink-200 rounded-xl focus:ring-pink-400 focus:border-pink-400 bg-pink-50 transition duration-300">
                </div>
                
                <p id="lookupMessage" class="error-message text-center text-red-500 font-semibold"></p>
                
                <div class="pt-4 flex flex-col space-y-4">
                    <button type="button" onclick="handleNameLookup()"
                        class="submit-button w-full py-4 text-lg font-semibold rounded-2xl bg-pink-400 text-white hover:bg-pink-500 focus:outline-none focus:ring-4 focus:ring-pink-300">
                        Find My Invitation
                    </button>
                    <!-- Button for viewing responses -->
                    <button type="button" onclick="showResponsesView()"
                        class="submit-button w-full py-2 text-md font-semibold rounded-2xl bg-gray-200 text-gray-600 hover:bg-gray-300 focus:outline-none focus:ring-4 focus:ring-gray-300">
                        View All RSVPs (Host Only)
                    </button>
                </div>
            </div>

            <!-- 2. Main RSVP Form (Hidden Initially) -->
            <form id="rsvpForm" class="space-y-6 hidden">

                <div id="seatInfo" class="p-4 rounded-xl bg-pink-100 text-pink-700 font-semibold border border-pink-300 text-center">
                    <!-- Dynamic seat allocation message will go here -->
                </div>

                <!-- Guest Name (Read-only) -->
                <div>
                    <label for="verifiedName" class="block text-sm font-medium text-pink-500 mb-2">Verified Guest Name(s)</label>
                    <input type="text" id="verifiedName" readonly
                        class="w-full p-3 border border-pink-200 rounded-xl bg-gray-50 text-gray-600">
                </div>

                <!-- Attendance Select -->
                <div>
                    <label for="attendance" class="block text-sm font-medium text-pink-500 mb-2">Will you be gracing our garden?</label>
                    <div class="relative">
                        <select id="attendance" name="attendance" required
                            class="w-full p-3 appearance-none border border-pink-200 rounded-xl focus:ring-pink-400 focus:border-pink-400 bg-pink-50 transition duration-300">
                            <option value="" disabled selected>Please choose one...</option>
                            <option value="attending">Yes, I will attend the celestial feast.</option>
                            <option value="declining">Regretfully, I must send my regards.</option>
                        </select>
                        <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-4 text-pink-400">
                            <svg class="h-4 w-4" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
                            </svg>
                        </div>
                    </div>
                </div>

                <!-- Guest Count (Conditional) -->
                <div id="guestCountContainer">
                    <label for="guestCount" class="block text-sm font-medium text-pink-500 mb-2">Number of Guests Attending (including yourself)</label>
                    <input type="number" id="guestCount" name="guestCount" min="0" value="0"
                        class="w-full p-3 border border-pink-200 rounded-xl focus:ring-pink-400 focus:border-pink-400 bg-pink-50 transition duration-300">
                    <p id="guestCountTip" class="text-xs text-gray-500 mt-1"></p>
                </div>

                <!-- Notes/Message Field (Optional) -->
                <div>
                    <label for="message" class="block text-sm font-medium text-pink-500 mb-2">A secret note for the hosts (optional)</label>
                    <textarea id="message" name="message" rows="3"
                        placeholder="Share a wish or a blessing..."
                        class="w-full p-3 border border-pink-200 rounded-xl focus:ring-pink-400 focus:border-pink-400 bg-pink-50 transition duration-300 resize-none bg-pink-50"></textarea>
                </div>

                <!-- Submission Button -->
                <div class="pt-4">
                    <button type="submit"
                        class="submit-button w-full py-4 text-lg font-semibold rounded-2xl bg-pink-400 text-white hover:bg-pink-500 focus:outline-none focus:ring-4 focus:ring-pink-300">
                        Send Your Reply
                    </button>
                </div>

            </form>

            <!-- 3. Success Message Container (Hidden Initially) -->
            <div id="successMessage" class="hidden mt-4 p-8 text-center rounded-3xl bg-pink-200 text-pink-800 font-semibold border border-pink-300">
                <h3 class="text-2xl font-elegant mb-2">Reply Sent!</h3>
                <p id="successText" class="font-body"></p>
                <button onclick="resetApp()" class="mt-4 text-sm text-pink-600 hover:text-pink-700 transition duration-150">Start New RSVP</button>
            </div>
            
            <!-- 4. Responses Viewer (Hidden Initially) -->
            <div id="responsesView" class="hidden space-y-6">
                <h3 class="text-2xl font-elegant text-pink-600 text-center border-b pb-2 border-pink-200">
                    Guest RSVPs
                </h3>
                <div id="rsvpList" class="space-y-4">
                    <!-- RSVP items will be dynamically inserted here -->
                    <p class="text-center text-gray-500 italic">Loading responses...</p>
                </div>
                <button onclick="resetApp()"
                    class="submit-button w-full py-2 text-md font-semibold rounded-2xl bg-gray-200 text-gray-600 hover:bg-gray-300 focus:outline-none focus:ring-4 focus:ring-gray-300">
                    Back to RSVP Form
                </button>
            </div>

        </div>
    </div>

    <script type="module">
        // --- FIREBASE IMPORTS ---
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, collection, setDoc, onSnapshot, query, where, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        
        // --- GLOBAL FIREBASE VARIABLES (MANDATORY) ---
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        let db;
        let auth;
        let userId = null;
        let isAuthReady = false;

        // --- GUEST LIST DATA ---
        const GUEST_LIST = {
            "analynzipagan": { name: "Analyn Zipagan", seats: 6 },
            "markanthonytorres": { name: "Mark Anthony Torres", seats: 2 },
            "markgenetorres": { name: "Markgene Torres", seats: 1 },
            "eugenetorres": { name: "Eugene Torres", seats: 1 },
            "randypedraja": { name: "Randy Pedraja", seats: 2 },
            "randellgalit": { name: "Randell Galit", seats: 2 },
            "roelquiatchon": { name: "Roel Quiatchon", seats: 3 },
            "randyquiatchon": { name: "Randy Quiatchon", seats: 2 },
            "vandamquiatchon": { name: "Vandam Quiatchon", seats: 7 },
            "kirkjustinelegasto": { name: "Kirk Justine Legasto", seats: 1 },
            "eunicelegasto": {name: "Eunice Legasto", seats: 1},
            "sharonlegasto": {name: "Sharon Legasto", seats: 1},
            "rainiertorres": { name: "Rainier Torres", seats: 1 },
            "kevintorres": { name: "Kevin Torres", seats: 3 },
            "vaughnmalabanan": { name: "Vaughn Malabanan", seats: 3 },
            "emanaureliollanto": { name: "Eman Aurelio Llanto", seats: 1 },
            "mosescarloscapuloy": { name: "Moses Carlos Capuloy", seats: 1 },
            "dewingabrieldominguez": { name: "Dewin Gabriel Dominguez", seats: 1 },
            "wilsonquijano": { name: "Wilson Quijano", seats: 1 },
            "eugenequiatchon": { name: "Eugene Quiatchon", seats: 7 },
            "deliavilla": { name: "Delia Villa", seats: 2 },
            "flordelizabenito": { name: "Flordeliza Benito", seats: 2 },
            "glecildavullag": { name: "Glecilda Vullag", seats: 2 },
            "margiepedraja": { name: "Margie Pedraja", seats: 3 },
            "maryannelajarca": { name: "Mary Anne Lajarca", seats: 4 },
            "ishievelasquez": { name: "Ishie Velasquez", seats: 4 },
            "sharontorres": { name: "Sharon Torres", seats: 3 },
            "ramonalcantara": { name: "Ramon Alcantara", seats: 2 },
            "pinamulingbayan": { name: "Pina Mulingbayan", seats: 3 },
            "lourdalynsalandanan": { name: "Lourdalyn Salandanan", seats: 4 },
            "alonaibanez": { name: "Alona Ibanez", seats: 2 },
            "ricaflores": { name: "Rica Flores", seats: 3 },
            "rjdelacueva": { name: "RJ Dela Cueva", seats: 2 },
            "mattienavarez": { name: "Mattie Navarez", seats: 2 },
            "avelitasales": { name: "Avelita Sales", seats: 2 },
            "teresacesario": { name: "Teresa Cesario", seats: 4 },
            "abbygalepamplona": { name: "Abbygale Pamplona", seats: 1 },
            "joyceannabiera": { name: "Joyce Ann Abiera", seats: 3 },
            "altheamariecarmelamarave": { name: "Althea Marie Carmela Marave", seats: 4 },
            "gracequiatchon": { name: "Grace Quiatchon", seats: 3 }, 
            "jorgeenaballesteros": { name: "Jorgeena Ballesteros", seats: 1 },
            "vielevillena": { name: "Viele Villena", seats: 1 },
            "mariacarmelamalabrigo": { name: "Maria Carmela Malabrigo", seats: 1 },
            "angelycacaraig": { name: "Angelyca Caraig", seats: 1 },
            "ryzajanemacasaet": { name: "Ryza Jane Macasaet", seats: 1 },
            "janicapanganiban": { name: "Janica Panganiban", seats: 1 },
            "sofiafherntolentino": { name: "Sofia Fhern Tolentino", seats: 1 },
            "jewelrichfontanilla": { name: "Jewel Rich Fontanilla", seats: 1 },
            "rhiannecrystelgaoiran": { name: "Rhianne Crystel Gaoiran", seats: 1 },
            "julieroseaclo": { name: "Julie Rose Aclo", seats: 1 },
            "sidcabrera": { name: "Sid Cabrera", seats: 5 },
            "drixcarandang": { name: "Drix Carandang", seats: 2 },
            "hanzlucillo": { name: "Hanz Lucillo", seats: 1 },
            "tedpamplona": { name: "Ted Pamplona", seats: 1 },
            "zoevillanueva": { name: "Zoe Villanueva", seats: 1 },
            "lemuelvincentmendoza": { name: "Lemuel Vincent Mendoza", seats: 1 },
            "joshuailloso": { name: "Joshua Illoso", seats: 1 },
            "kevinretardo": { name: "Kevin Retardo", seats: 1 },
            "ernestmagsombol": { name: "Ernest Magsombol", seats: 1 },
            "lauderdaleaustria": { name: "Lauderdale Austria", seats: 1 },
            "joaquinmendoza": { name: "Joaquin Mendoza", seats: 1 },
            "nathanjameseje": { name: "Nathan James Eje", seats: 1 },
            "zenarkinmanalo": { name: "Zen Arkin Manalo", seats: 1 },
            "janinelucillo": { name: "Janine Lucillo", seats: 1 },
            "josalea": { name: "Jos Alea", seats: 1 },
            "kensobremisana": { name: "Ken Sobremisana", seats: 1 },
            "princescapuno": { name: "Princes Capuno", seats: 1 },
            "khiaalyannacastillo": { name: "Khia Alyanna Castillo", seats: 1 },
            "jasmineflores": { name: "Jasmine Flores", seats: 1 },
            "kairikaragdag": { name: "Kairi Karagdag", seats: 1 },
            "jienlaurenlagitao": { name: "Jien Lauren Lagitao", seats: 1 },
            "zoefrancheskagarcia": { name: "Zoe Francheska Garcia", seats: 1 },
            "orlandomiguelendaya": { name: "Orlando Miguel Endaya", seats: 1 },
            "theresadelara": { name: "Theresa De Lara", seats: 1 },
            "jirehhumphreyilagan": { name: "Jireh Humphrey Ilagan", seats: 1 },
            "winchestersapinoso": { name: "Winchester Sapinoso", seats: 1 },
            "fidelitybancoro": { name: "Fidelity Bancoro", seats: 1 },
            "jhanzenbenedicto": { name: "Jhanzen Benedicto", seats: 1 },
            "yannikajoypensotes": { name: "Yannika Joy Pensotes", seats: 1 },
            "nardengsanujan": { name: "Nardeng San Juan", seats: 2 },
            "zenaidamalabanan": { name: "Zenaida Malabanan", seats: 1 },
            "soledadquiatchon": { name: "Soledad Quiatchon", seats: 2 },
            "lanietorres": { name: "Lanie Torres", seats: 2 },
            "ailapenaverde": { name: "Aila Penaverde", seats: 2 },
            "lindaurriza": { name: "Linda Urriza", seats: 1 },
            "ivyborbon": { name: "Ivy Borbon", seats: 1 },
            "celingmanalo": { name: "Celing Manalo", seats: 4 },
            "jerrypanghulan": { name: "Jerry Panghulan", seats: 2 },
            "jerrymalate": { name: "Jerry Malate", seats: 2 },
            "jayson": { name: "Jayson Manabe", seats: 2 },
            "reynaldoroa": { name: "Reynaldo Roa", seats: 2 },
            "adelbastante": { name: "Adel Bastante", seats: 2 },
            "helencastillo": { name: "Helen Castillo", seats: 2 }
        };

        let currentGuestData = null; 

        document.addEventListener('DOMContentLoaded', async () => {
            const form = document.getElementById('rsvpForm');
            const attendanceSelect = document.getElementById('attendance');
            
            // --- Elements for Lookup ---
            const lookupSection = document.getElementById('lookupSection');
            const lookupInput = document.getElementById('lookupName');
            const lookupMessage = document.getElementById('lookupMessage');

            // --- Elements for Form ---
            const guestCountInput = document.getElementById('guestCount');
            const guestCountContainer = document.getElementById('guestCountContainer');
            const guestCountTip = document.getElementById('guestCountTip');
            const verifiedNameInput = document.getElementById('verifiedName');
            const seatInfo = document.getElementById('seatInfo');

            // --- Elements for Success ---
            const successMessageDiv = document.getElementById('successMessage');
            const successText = document.getElementById('successText');

            // --- Elements for Responses View ---
            const responsesView = document.getElementById('responsesView');
            const rsvpList = document.getElementById('rsvpList');

            // --- FIREBASE INITIALIZATION & AUTHENTICATION ---
            if (Object.keys(firebaseConfig).length > 0) {
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                auth = getAuth(app);
                
                try {
                    if (initialAuthToken) {
                        await signInWithCustomToken(auth, initialAuthToken);
                    } else {
                        await signInAnonymously(auth);
                    }
                } catch (error) {
                    console.error("Firebase Auth Error:", error);
                }

                onAuthStateChanged(auth, (user) => {
                    if (user) {
                        userId = user.uid;
                    } else {
                        // Use a fallback random ID if auth fails, though the security rules may prevent writing.
                        userId = crypto.randomUUID(); 
                    }
                    isAuthReady = true;
                });
            } else {
                console.warn("Firebase configuration not found. Data will not be saved or loaded.");
                isAuthReady = true;
            }

            // --- Utility Functions ---

            function getRsvpsCollection() {
                if (!db || !userId) return null;
                // Private data path: /artifacts/{appId}/users/{userId}/rsvps
                return collection(db, 'artifacts', appId, 'users', userId, 'rsvps');
            }

            function normalizeName(name) {
                // Remove all non-alphanumeric characters (except spaces/apostrophes), then remove spaces and convert to lowercase
                return name.trim().toLowerCase().replace(/[^a-z0-9]/g, '');
            }

            function displayMessageBox(message, type = 'info') {
                const existingBox = document.querySelector('.message-box');
                if (existingBox) existingBox.remove();

                const bgColor = type === 'error' ? 'bg-red-200 text-red-700' : 'bg-pink-300 text-pink-800';
                
                const messageBox = document.createElement('div');
                messageBox.className = `message-box fixed top-4 left-1/2 transform -translate-x-1/2 p-4 rounded-xl shadow-lg z-50 transition-all duration-300 ${bgColor}`;
                messageBox.textContent = message;

                document.body.appendChild(messageBox);

                setTimeout(() => {
                    messageBox.remove();
                }, 4000);
            }

            // --- Lookup Handlers ---
            window.handleNameLookup = function() {
                const inputName = lookupInput.value.trim();
                lookupMessage.textContent = ''; 
                
                if (!inputName) {
                    lookupMessage.textContent = "Please enter the full name on your invitation.";
                    return;
                }

                const normalizedInput = normalizeName(inputName);
                currentGuestData = GUEST_LIST[normalizedInput];
                
                if (currentGuestData) {
                    showRSVPForm();
                } else {
                    lookupMessage.textContent = "We couldn't find an invitation for that name. Please check for spelling or contact the hosts.";
                }
            }

            function showRSVPForm() {
                if (!currentGuestData) return;
                
                lookupSection.classList.add('hidden');
                form.classList.remove('hidden');
                responsesView.classList.add('hidden');
                successMessageDiv.classList.add('hidden');

                const maxSeats = currentGuestData.seats;
                const minGuests = maxSeats > 0 ? 1 : 0; 
                
                verifiedNameInput.value = currentGuestData.name;
                
                guestCountInput.max = maxSeats;
                guestCountInput.min = minGuests;
                
                // Set default value to max seats if seats > 0, otherwise 0
                guestCountInput.value = maxSeats; 

                // Update Seat Info block
                if (maxSeats > 0) {
                    seatInfo.innerHTML = `You are allocated a total of <span class="text-pink-600 text-xl font-bold">${maxSeats}</span> seats for your party.`;
                } else {
                    seatInfo.innerHTML = `While we love you, unfortunately, your invitation does not include a seat for this gathering. Please send your regards.`;
                    // If no seats, default to declining
                    attendanceSelect.value = 'declining'; 
                    guestCountContainer.classList.add('hidden');
                    guestCountInput.value = 0;
                    guestCountInput.removeAttribute('required');
                }
                
                // Set guest count tip
                guestCountTip.textContent = `Please enter the exact number of people attending, up to ${maxSeats}.`;
            }

            // --- Responses View Handlers ---
            window.showResponsesView = function() {
                if (!isAuthReady || !userId) {
                    displayMessageBox("Authentication is still loading. Please try again in a moment.", "error");
                    return;
                }
                
                lookupSection.classList.add('hidden');
                form.classList.add('hidden');
                successMessageDiv.classList.add('hidden');
                responsesView.classList.remove('hidden');

                loadResponses();
            }

            function loadResponses() {
                const rsvpCol = getRsvpsCollection();
                if (!rsvpCol) {
                    rsvpList.innerHTML = `<p class="text-center text-red-500 font-semibold">Database is not ready or configuration missing.</p>`;
                    return;
                }
                
                // Listen for real-time changes
                onSnapshot(rsvpCol, (snapshot) => {
                    const responses = [];
                    snapshot.forEach(doc => {
                        responses.push({ id: doc.id, ...doc.data() });
                    });
                    
                    renderResponses(responses);
                }, (error) => {
                    console.error("Error loading RSVPs:", error);
                    rsvpList.innerHTML = `<p class="text-center text-red-500 font-semibold">Error loading RSVPs. Check console for details.</p>`;
                });
            }

            function renderResponses(responses) {
                rsvpList.innerHTML = ''; // Clear previous list
                
                if (responses.length === 0) {
                    rsvpList.innerHTML = `<p class="text-center text-gray-500 italic p-4 bg-pink-50 rounded-lg">No RSVPs have been submitted yet.</p>`;
                    return;
                }

                // Sort by timestamp if available
                responses.sort((a, b) => (b.timestamp?.toMillis() || 0) - (a.timestamp?.toMillis() || 0));

                responses.forEach(rsvp => {
                    const isAttending = rsvp.attendance === 'attending';
                    const statusColor = isAttending ? 'bg-green-100 text-green-700' : 'bg-red-100 text-red-700';
                    const icon = isAttending ? '✅' : '❌';

                    const item = document.createElement('div');
                    item.className = 'p-4 rounded-xl shadow-sm bg-white border border-pink-100 space-y-2';
                    item.innerHTML = `
                        <div class="flex justify-between items-center border-b pb-2">
                            <h4 class="text-lg font-semibold text-pink-600">${rsvp.name}</h4>
                            <span class="px-3 py-1 rounded-full text-xs font-bold ${statusColor}">${icon} ${isAttending ? 'Attending' : 'Declined'}</span>
                        </div>
                        <p class="text-gray-600 text-sm">
                            <span class="font-medium">Guests:</span> ${rsvp.guests_attending}
                        </p>
                        ${rsvp.message ? `<p class="text-gray-600 text-sm italic">
                            <span class="font-medium text-pink-500">Note:</span> "${rsvp.message}"
                        </p>` : ''}
                    `;
                    rsvpList.appendChild(item);
                });
            }

            // --- Form Submission Logic ---
            form.addEventListener('submit', async (e) => {
                e.preventDefault();

                if (!isAuthReady) {
                    displayMessageBox("Please wait for the authentication process to complete.", "error");
                    return;
                }

                const attendance = attendanceSelect.value;
                const maxSeats = currentGuestData.seats;
                let guests = 0;

                if (attendance === 'attending') {
                    guests = parseInt(guestCountInput.value, 10);
                    
                    if (guests < 1 || guests > maxSeats) {
                        displayMessageBox(`You must RSVP for between 1 and ${maxSeats} guests.`, "error");
                        return;
                    }
                }
                
                const normalizedName = normalizeName(currentGuestData.name);

                // Final submission data object
                const formData = {
                    name: currentGuestData.name,
                    normalizedName: normalizedName, // For easy lookup/querying if needed
                    attendance: attendance,
                    guests_attending: guests,
                    message: document.getElementById('message').value,
                    timestamp: serverTimestamp() // Adds server-side creation time
                };

                const rsvpCol = getRsvpsCollection();

                try {
                    // Use the normalized name as the document ID for easy overwriting/updating of RSVP
                    const rsvpDocRef = doc(rsvpCol, normalizedName); 
                    await setDoc(rsvpDocRef, formData);

                    // Update Success Message
                    form.classList.add('hidden');
                    successMessageDiv.classList.remove('hidden');
                    
                    if (formData.attendance === 'attending') {
                        successText.textContent = `We are delighted that ${formData.name} will be joining the celestial feast! You have confirmed attendance for ${formData.guests_attending} guest(s). Your RSVP has been saved.`;
                    } else {
                        successText.textContent = `Thank you for sending your regards, ${formData.name}. We will miss you at the gathering. Your RSVP has been saved.`;
                    }

                } catch (error) {
                    console.error("Error saving RSVP:", error);
                    displayMessageBox("Failed to save RSVP. Check the console for database errors.", "error");
                }
            });
            
            // --- App Reset (For Navigation) ---
            window.resetApp = function() {
                currentGuestData = null;
                lookupInput.value = '';
                lookupMessage.textContent = '';
                
                form.reset();
                form.classList.add('hidden');
                successMessageDiv.classList.add('hidden');
                responsesView.classList.add('hidden');
                lookupSection.classList.remove('hidden');
            }

            // Initial setup to show lookup section
            resetApp();
        });
    </script>
</body>
</html>
