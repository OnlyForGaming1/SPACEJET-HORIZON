<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SpaceJet Horizon - Endless 3D Low-Poly Jet Racer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:ital,wght@0,600;0,700;1,700&family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
        }
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #0b132b;
            font-family: 'Inter', sans-serif;
        }
        #game-canvas {
            display: block;
            width: 100%;
            height: 100%;
            touch-action: none;
        }
        .font-display {
            font-family: 'Chakra Petch', sans-serif;
        }
        .hud-glass {
            background: rgba(11, 19, 43, 0.55);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid rgba(56, 189, 248, 0.28);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
        }
        .btn-jet {
            background: linear-gradient(135deg, #0ea5e9 0%, #2563eb 100%);
            border: 1px solid rgba(125, 211, 252, 0.6);
            box-shadow: 0 4px 20px rgba(14, 165, 233, 0.55), inset 0 1px 1px rgba(255, 255, 255, 0.4);
            transition: transform 0.12s ease, filter 0.15s ease;
        }
        .btn-jet:hover {
            filter: brightness(1.12);
            transform: translateY(-2px);
        }
        .btn-jet:active {
            transform: translateY(1px);
        }
        .touch-pad {
            background: rgba(15, 23, 42, 0.45);
            backdrop-filter: blur(8px);
            border: 2px solid rgba(56, 189, 248, 0.35);
            transition: background 0.1s, transform 0.1s;
        }
        .touch-pad:active, .touch-pad.active {
            background: rgba(14, 165, 233, 0.55);
            border-color: #7dd3fc;
            transform: scale(0.95);
        }
        @keyframes boostFlash {
            0%, 100% { text-shadow: 0 0 10px rgba(56, 189, 248, 0.8); }
            50% { text-shadow: 0 0 24px rgba(125, 211, 252, 1); }
        }
        .boost-text {
            animation: boostFlash 0.5s infinite;
        }
    </style>
</head>
<body class="relative w-full h-full">

    <!-- 3D Render Canvas -->
    <canvas id="game-canvas"></canvas>

    <!-- In-Flight HUD -->
    <div id="hud" class="hidden absolute top-0 left-0 w-full p-4 md:p-6 flex justify-between items-start pointer-events-none z-10">
        <!-- Distance & Multiplier -->
        <div class="flex flex-col gap-2">
            <div class="hud-glass rounded-2xl px-4 py-2.5 md:px-5 md:py-3">
                <div class="text-[10px] md:text-xs uppercase tracking-widest text-sky-300/80 font-semibold">Score</div>
                <div id="score-val" class="font-display text-2xl md:text-4xl font-bold tracking-tight text-white">0</div>
            </div>
            <div class="flex items-center gap-2">
                <div class="hud-glass rounded-xl px-3 py-1.5 text-xs font-display font-bold text-sky-300">
                    DIST: <span id="dist-val" class="text-white">0</span>m
                </div>
                <div id="mult-badge" class="hud-glass rounded-xl px-3 py-1.5 text-xs font-display font-bold text-amber-300 border-amber-400/40">
                    x<span id="mult-val">1</span>
                </div>
            </div>
        </div>

        <!-- Hull Shield Integrity -->
        <div class="flex flex-col items-center">
            <div class="hud-glass rounded-2xl px-4 py-2.5 md:px-6 md:py-3 min-w-[140px] md:min-w-[190px]">
                <div class="flex justify-between items-center mb-1.5">
                    <span class="text-[10px] md:text-xs uppercase tracking-widest text-sky-300/80 font-semibold">Hull Shield</span>
                    <span id="shield-pct" class="font-display text-xs font-bold text-emerald-400">100%</span>
                </div>
                <div class="w-full h-2.5 bg-slate-900/90 rounded-full overflow-hidden border border-sky-400/20">
                    <div id="shield-bar" class="h-full bg-gradient-to-r from-emerald-400 to-sky-400 transition-all duration-200" style="width: 100%"></div>
                </div>
            </div>
            <div id="ring-toast" class="mt-2 opacity-0 transition-all duration-300 transform -translate-y-2 bg-sky-400/90 text-slate-950 font-display font-bold text-xs md:text-sm px-3.5 py-1 rounded-full shadow-lg">
                BOOST RING! +250
            </div>
        </div>

        <!-- Mach Speedometer & Camera Toggle -->
        <div class="flex flex-col items-end gap-2">
            <div class="hud-glass rounded-2xl px-4 py-2.5 md:px-5 md:py-3 text-right">
                <div class="text-[10px] md:text-xs uppercase tracking-widest text-sky-300/80 font-semibold">Velocity</div>
                <div class="flex items-baseline justify-end gap-1">
                    <span id="speed-val" class="font-display text-2xl md:text-4xl font-bold text-white">850</span>
                    <span class="text-xs font-bold text-sky-400">KM/H</span>
                </div>
            </div>
            <button id="btn-cam" class="pointer-events-auto hud-glass hover:bg-sky-900/50 active:scale-95 transition rounded-xl px-3 py-2 text-xs font-semibold text-sky-100 flex items-center gap-1.5 cursor-pointer">
                <svg class="w-4 h-4 text-sky-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
                <span id="cam-label">Chase View</span>
            </button>
        </div>
    </div>

    <!-- Start Screen Overlay -->
    <div id="start-screen" class="absolute inset-0 z-20 flex items-center justify-center p-4 bg-gradient-to-t from-slate-950/80 via-slate-900/35 to-transparent">
        <div class="hud-glass max-w-lg w-full rounded-3xl p-6 md:p-8 text-center text-slate-100 border border-sky-400/30">
            <div class="inline-block px-3 py-1 rounded-full bg-sky-500/20 border border-sky-400/40 text-sky-300 text-xs font-bold tracking-widest uppercase mb-3">
                Endless Low-Poly Flight
            </div>
            <h1 class="font-display text-4xl md:text-6xl font-bold tracking-tight text-white drop-shadow-md mb-2 italic">
                SPACEJET HORIZON
            </h1>
            <p class="text-slate-300 text-sm md:text-base mb-6 leading-relaxed">
                Pilot your twin-thruster starfighter at supersonic speeds through an endless scenic valley and orbital canyon. Thread glowing energy rings and dodge floating monoliths.
            </p>

            <div class="grid grid-cols-2 gap-3 text-left text-xs md:text-sm bg-slate-950/60 rounded-2xl p-4 mb-6 border border-sky-300/15">
                <div>
                    <span class="text-sky-400 font-bold block mb-1">FLIGHT CONTROLS</span>
                    <span class="text-slate-300 block">• <b>WASD / Arrows</b> Pitch & Steer</span>
                    <span class="text-slate-300 block">• <b>SPACE / Shift</b> Afterburner</span>
                    <span class="text-slate-300 block">• <b>Q / E</b> Barrel Roll Dodge</span>
                    <span class="text-slate-300 block">• <b>Touch / Drag</b> Steer on Mobile</span>
                </div>
                <div>
                    <span class="text-sky-400 font-bold block mb-1">FLIGHT OBJECTIVES</span>
                    <span class="text-slate-300 block">• Fly through cyan Boost Rings</span>
                    <span class="text-slate-300 block">• Chain rings for Score Multiplier</span>
                    <span class="text-slate-300 block">• Avoid canyon pillars & asteroids</span>
                    <span class="text-slate-300 block">• Survive as speed climbs!</span>
                </div>
            </div>

            <button id="btn-start" class="btn-jet w-full py-4 rounded-2xl font-display text-xl md:text-2xl font-bold text-white tracking-wider uppercase cursor-pointer">
                Launch Jet
            </button>
        </div>
    </div>

    <!-- Game Over Overlay -->
    <div id="gameover-screen" class="hidden absolute inset-0 z-20 flex items-center justify-center p-4 bg-slate-950/80 backdrop-blur-sm">
        <div class="hud-glass max-w-md w-full rounded-3xl p-6 md:p-8 text-center text-slate-100 border border-sky-400/30">
            <div class="text-rose-400 text-xs font-bold tracking-widest uppercase mb-1">Hull Breached</div>
            <h2 class="font-display text-4xl md:text-5xl font-bold text-white mb-6 italic">FLIGHT ENDED</h2>

            <div class="grid grid-cols-2 gap-3 mb-6">
                <div class="bg-slate-950/60 rounded-2xl p-3.5 border border-sky-300/15">
                    <div class="text-xs text-sky-300/75 uppercase">Final Score</div>
                    <div id="final-score" class="font-display text-2xl md:text-3xl font-bold text-sky-400">0</div>
                </div>
                <div class="bg-slate-950/60 rounded-2xl p-3.5 border border-sky-300/15">
                    <div class="text-xs text-sky-300/75 uppercase">Distance</div>
                    <div id="final-dist" class="font-display text-2xl md:text-3xl font-bold text-white">0m</div>
                </div>
                <div class="bg-slate-950/60 rounded-2xl p-3.5 border border-sky-300/15 col-span-2">
                    <div class="text-xs text-sky-300/75 uppercase">Rings Cleared</div>
                    <div id="final-rings" class="font-display text-xl md:text-2xl font-bold text-emerald-400">0 RINGS</div>
                </div>
            </div>

            <button id="btn-restart" class="btn-jet w-full py-4 rounded-2xl font-display text-xl font-bold text-white tracking-wider uppercase cursor-pointer">
                Fly Again
            </button>
        </div>
    </div>

    <!-- Mobile Touch Controls -->
    <div id="touch-controls" class="hidden md:hidden fixed bottom-5 left-0 w-full px-5 flex justify-between items-end z-10 pointer-events-none">
        <!-- Virtual Flight Stick Area -->
        <div class="grid grid-cols-3 gap-1.5 pointer-events-auto">
            <div></div>
            <button id="t-up" class="touch-pad w-14 h-14 rounded-xl flex items-center justify-center text-white">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 15l7-7 7 7"></path></svg>
            </button>
            <div></div>
            <button id="t-left" class="touch-pad w-14 h-14 rounded-xl flex items-center justify-center text-white">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7"></path></svg>
            </button>
            <button id="t-down" class="touch-pad w-14 h-14 rounded-xl flex items-center justify-center text-white">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M19 9l-7 7-7-7"></path></svg>
            </button>
            <button id="t-right" class="touch-pad w-14 h-14 rounded-xl flex items-center justify-center text-white">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7"></path></svg>
            </button>
        </div>

        <!-- Roll & Afterburner -->
        <div class="flex gap-3 pointer-events-auto">
            <button id="t-roll" class="touch-pad px-4 h-16 rounded-2xl flex items-center justify-center font-display font-bold text-xs tracking-wider text-sky-200">
                ROLL
            </button>
            <button id="t-boost" class="touch-pad px-5 h-16 rounded-2xl flex items-center justify-center font-display font-bold text-sm tracking-wider text-white bg-sky-500/40 border-sky-300">
                BOOST
            </button>
        </div>
    </div>

    <script>
        /**
         * SPACEJET HORIZON - Endless 3D Low-Poly Space-Jet Canyon Racer
         * Inspired by vibrant stylized jet-racing aesthetics:
         * - Crisp white/red/blue low-poly twin-engine interceptor with glowing blue plasma thrusters & wingtip ribbons
         * - Endless streaming scenic river-valley & floating orbital canyon chunks
         * - Smooth 60fps interpolated flight physics with banking roll, pitch, barrel-roll dodge, and afterburner FOV surge
         * - Glowing cyan boost rings, floating low-poly asteroids, and canyon monoliths
         */

        const CONFIG = {
            segmentLength: 120,
            visibleSegments: 9,
            corridorWidth: 58,
            minAltitude: 6,
            maxAltitude: 44,
            baseSpeed: 72,
            maxSpeed: 155,
            boostBonusSpeed: 42,
            lateralAccel: 95,
            verticalAccel: 75,
            damping: 5.5
        };

        let scene, camera, renderer, dirLight, clock;
        let jetGroup, jetBodyGroup, leftFlame, rightFlame, leftWingTrail, rightWingTrail;
        let trailPositionsL = [], trailPositionsR = [];
        const TRAIL_LENGTH = 26;

        // Game state
        let gameState = 'START'; // START, PLAYING, GAMEOVER
        let score = 0;
        let distance = 0;
        let shield = 100;
        let multiplier = 1;
        let ringsCleared = 0;
        let boostFuel = 1.0;
        let boostTimer = 0;
        let hitFlashTimer = 0;
        let screenShake = 0;

        // Jet physics state
        const jet = {
            pos: new THREE.Vector3(0, 18, 0),
            vel: new THREE.Vector3(0, 0, -CONFIG.baseSpeed),
            targetBank: 0,
            currentBank: 0,
            targetPitch: 0,
            currentPitch: 0,
            barrelRollAngle: 0,
            barrelRolling: false,
            barrelRollDir: 1
        };

        // World streaming pools
        const segments = [];
        let nextSegmentIndex = 0;
        const particles = [];

        // Camera state
        let cameraMode = 0; // 0: Dynamic Chase, 1: Cockpit / Nose Cam
        let baseFov = 60;

        // Input state
        const keys = {
            up: false,
            down: false,
            left: false,
            right: false,
            boost: false
        };

        // Shared Materials
        const MATS = {};

        function init() {
            const canvas = document.getElementById('game-canvas');
            clock = new THREE.Clock();

            renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            renderer.toneMappingExposure = 1.1;

            scene = new THREE.Scene();
            // Vibrant high-altitude sky blue fading into atmospheric horizon mist
            scene.background = new THREE.Color(0x56b4e9);
            scene.fog = new THREE.FogExp2(0x8fd3f4, 0.00145);

            camera = new THREE.PerspectiveCamera(baseFov, window.innerWidth / window.innerHeight, 0.5, 1100);

            initMaterials();
            initLighting();
            initSkyAndClouds();
            initJet();
            initParticlePool();
            setupInputs();

            resetWorld();
            window.addEventListener('resize', onWindowResize);
            animate();
        }

        function initMaterials() {
            MATS.grass = new THREE.MeshStandardMaterial({
                vertexColors: true,
                roughness: 0.85,
                flatShading: true
            });
            MATS.water = new THREE.MeshStandardMaterial({
                color: 0x2299dd,
                roughness: 0.25,
                metalness: 0.3,
                flatShading: true
            });
            MATS.mountain = new THREE.MeshStandardMaterial({
                color: 0x5c6b73,
                roughness: 0.9,
                flatShading: true
            });
            MATS.snowCap = new THREE.MeshStandardMaterial({
                color: 0xf8fafc,
                roughness: 0.6,
                flatShading: true
            });
            MATS.asteroid = new THREE.MeshStandardMaterial({
                color: 0x475569,
                roughness: 0.85,
                metalness: 0.15,
                flatShading: true
            });
            MATS.crystal = new THREE.MeshStandardMaterial({
                color: 0xf43f5e,
                emissive: 0xbe123c,
                emissiveIntensity: 0.45,
                roughness: 0.3,
                flatShading: true
            });
            MATS.ring = new THREE.MeshStandardMaterial({
                color: 0x38bdf8,
                emissive: 0x0284c7,
                emissiveIntensity: 1.2,
                roughness: 0.2,
                flatShading: true
            });
        }

        function initLighting() {
            const hemi = new THREE.HemisphereLight(0xe0f2fe, 0x3b7a57, 0.9);
            scene.add(hemi);

            dirLight = new THREE.DirectionalLight(0xfffbeb, 1.5);
            dirLight.position.set(80, 140, 60);
            dirLight.castShadow = true;
            dirLight.shadow.mapSize.width = 1024;
            dirLight.shadow.mapSize.height = 1024;
            const d = 90;
            dirLight.shadow.camera.left = -d;
            dirLight.shadow.camera.right = d;
            dirLight.shadow.camera.top = d;
            dirLight.shadow.camera.bottom = -d;
            scene.add(dirLight);
            scene.add(dirLight.target);
        }

        function initSkyAndClouds() {
            // Sky gradient dome
            const skyGeo = new THREE.SphereGeometry(950, 24, 16);
            const pos = skyGeo.attributes.position;
            const cols = [];
            const topCol = new THREE.Color(0x1d4ed8);
            const midCol = new THREE.Color(0x38bdf8);
            const horCol = new THREE.Color(0xbae6fd);

            for (let i = 0; i < pos.count; i++) {
                const t = Math.max(0, Math.min(1, pos.getY(i) / 480));
                const c = new THREE.Color();
                if (t < 0.3) c.lerpColors(horCol, midCol, t / 0.3);
                else c.lerpColors(midCol, topCol, (t - 0.3) / 0.7);
                cols.push(c.r, c.g, c.b);
            }
            skyGeo.setAttribute('color', new THREE.Float32BufferAttribute(cols, 3));
            const skyMesh = new THREE.Mesh(skyGeo, new THREE.MeshBasicMaterial({ vertexColors: true, side: THREE.BackSide, fog: false }));
            scene.add(skyMesh);
        }

        // --- SLEEK LOW-POLY TWIN-THRUSTER SPACEJET ---
        function initJet() {
            jetGroup = new THREE.Group();
            jetBodyGroup = new THREE.Group();
            jetGroup.add(jetBodyGroup);

            const whiteHull = new THREE.MeshStandardMaterial({ color: 0xf8fafc, roughness: 0.3, metalness: 0.15, flatShading: true });
            const redWing   = new THREE.MeshStandardMaterial({ color: 0xef4444, roughness: 0.4, flatShading: true });
            const blueFin   = new THREE.MeshStandardMaterial({ color: 0x2563eb, roughness: 0.4, flatShading: true });
            const darkMetal = new THREE.MeshStandardMaterial({ color: 0x1e293b, roughness: 0.6, metalness: 0.5, flatShading: true });
            const canopyMat = new THREE.MeshStandardMaterial({ color: 0x0f172a, roughness: 0.1, metalness: 0.85, flatShading: true });

            // Sleek Forward Fuselage Cone
            const noseGeo = new THREE.ConeGeometry(0.85, 4.6, 6);
            noseGeo.rotateX(-Math.PI / 2);
            noseGeo.scale(1.15, 0.72, 1);
            const nose = new THREE.Mesh(noseGeo, whiteHull);
            nose.position.set(0, 0, -2.5);
            nose.castShadow = true;
            jetBodyGroup.add(nose);

            // Red Nose Tip Accent
            const tipGeo = new THREE.ConeGeometry(0.32, 1.3, 6);
            tipGeo.rotateX(-Math.PI / 2);
            tipGeo.scale(1.15, 0.72, 1);
            const tip = new THREE.Mesh(tipGeo, redWing);
            tip.position.set(0, 0, -4.3);
            jetBodyGroup.add(tip);

            // Main Fuselage Body
            const bodyGeo = new THREE.CylinderGeometry(0.85, 0.95, 3.6, 6);
            bodyGeo.rotateX(-Math.PI / 2);
            bodyGeo.scale(1.2, 0.75, 1);
            const body = new THREE.Mesh(bodyGeo, whiteHull);
            body.position.set(0, 0, 0.8);
            body.castShadow = true;
            jetBodyGroup.add(body);

            // Tinted Fighter Canopy
            const canopyGeo = new THREE.SphereGeometry(0.62, 8, 6);
            canopyGeo.scale(0.85, 0.65, 2.2);
            const canopy = new THREE.Mesh(canopyGeo, canopyMat);
            canopy.position.set(0, 0.48, -0.85);
            jetBodyGroup.add(canopy);

            // Swept Delta Wings (Red & White)
            const wingShape = new THREE.BufferGeometry();
            const wingVerts = new Float32Array([
                // Left Wing
                -0.7, 0, -0.5,
                -4.4, -0.1, 1.9,
                -0.8, 0, 2.2,
                // Right Wing
                 0.7, 0, -0.5,
                 0.8, 0, 2.2,
                 4.4, -0.1, 1.9
            ]);
            wingShape.setAttribute('position', new THREE.BufferAttribute(wingVerts, 3));
            wingShape.computeVertexNormals();
            const wings = new THREE.Mesh(wingShape, redWing);
            wings.castShadow = true;
            jetBodyGroup.add(wings);

            // Wingtip Vertical Stabilizers (Blue)
            const finGeo = new THREE.BoxGeometry(0.14, 1.15, 1.35);
            const leftFin = new THREE.Mesh(finGeo, blueFin);
            leftFin.position.set(-1.35, 0.55, 1.65);
            leftFin.rotation.z = 0.25;
            jetBodyGroup.add(leftFin);

            const rightFin = new THREE.Mesh(finGeo, blueFin);
            rightFin.position.set(1.35, 0.55, 1.65);
            rightFin.rotation.z = -0.25;
            jetBodyGroup.add(rightFin);

            // Twin Rear Engine Nozzles & Glowing Plasma Cones
            const nozzleGeo = new THREE.CylinderGeometry(0.36, 0.44, 0.7, 8);
            nozzleGeo.rotateX(Math.PI / 2);

            const leftNozzle = new THREE.Mesh(nozzleGeo, darkMetal);
            leftNozzle.position.set(-0.48, 0, 2.75);
            jetBodyGroup.add(leftNozzle);

            const rightNozzle = new THREE.Mesh(nozzleGeo, darkMetal);
            rightNozzle.position.set(0.48, 0, 2.75);
            jetBodyGroup.add(rightNozzle);

            const flameGeo = new THREE.ConeGeometry(0.34, 2.4, 8);
            flameGeo.rotateX(Math.PI / 2);
            const flameMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.9 });

            leftFlame = new THREE.Mesh(flameGeo, flameMat);
            leftFlame.position.set(-0.48, 0, 4.1);
            jetBodyGroup.add(leftFlame);

            rightFlame = new THREE.Mesh(flameGeo, flameMat);
            rightFlame.position.set(0.48, 0, 4.1);
            jetBodyGroup.add(rightFlame);

            // Wingtip Contrail Ribbons
            const ribbonMat = new THREE.LineBasicMaterial({ color: 0xe0f2fe, transparent: true, opacity: 0.65 });
            leftWingTrail = new THREE.Line(new THREE.BufferGeometry(), ribbonMat);
            rightWingTrail = new THREE.Line(new THREE.BufferGeometry(), ribbonMat);
            scene.add(leftWingTrail);
            scene.add(rightWingTrail);

            jetGroup.position.copy(jet.pos);
            scene.add(jetGroup);
        }

        // --- ENDLESS SCENIC CANYON & ORBITAL CORRIDOR GENERATOR ---
        function createSegment(index) {
            const segGroup = new THREE.Group();
            const len = CONFIG.segmentLength;
            const zCenter = -index * len;

            // 1. Low-Poly Valley Terrain Patchwork + Central River Channel
            const width = 340;
            const geo = new THREE.PlaneGeometry(width, len, 18, 6);
            geo.rotateX(-Math.PI / 2);
            const nonIdx = geo.toNonIndexed();
            const pos = nonIdx.attributes.position;
            const colors = [];

            const fieldGreen1 = new THREE.Color(0x529446);
            const fieldGreen2 = new THREE.Color(0x6fb054);
            const fieldGold   = new THREE.Color(0xc9b458);
            const cliffStone  = new THREE.Color(0x64748b);

            for (let i = 0; i < pos.count; i += 3) {
                let avgX = 0;
                for (let v = 0; v < 3; v++) {
                    const vx = pos.getX(i + v);
                    const vz = pos.getZ(i + v) + zCenter;
                    avgX += vx;

                    // Create a dramatic canyon valley: low flat river bed in center, tall jagged peaks on outer sides
                    const absX = Math.abs(vx);
                    let vy = -6;
                    if (absX > 48) {
                        const ridge = (absX - 48) * 0.55;
                        const crag = Math.sin(vx * 0.08 + vz * 0.04) * 14 + Math.cos(vz * 0.07) * 9;
                        vy = -6 + ridge + Math.max(0, crag);
                    } else {
                        vy = -6 + Math.sin(vx * 0.1 + vz * 0.05) * 1.4;
                    }
                    pos.setY(i + v, vy);
                }
                avgX /= 3;

                const c = new THREE.Color();
                const absAvgX = Math.abs(avgX);
                if (absAvgX > 65) {
                    c.copy(cliffStone).offsetHSL(0, 0, ((i % 5) - 2) * 0.02);
                } else {
                    const patch = (Math.sin(avgX * 0.15 + index * 1.7) + 1) * 0.5;
                    if (patch < 0.4) c.copy(fieldGreen1);
                    else if (patch < 0.78) c.copy(fieldGreen2);
                    else c.copy(fieldGold);
                }

                for (let v = 0; v < 3; v++) colors.push(c.r, c.g, c.b);
            }
            nonIdx.setAttribute('color', new THREE.Float32BufferAttribute(colors, 3));
            nonIdx.computeVertexNormals();

            const groundMesh = new THREE.Mesh(nonIdx, MATS.grass);
            groundMesh.position.set(0, 0, zCenter);
            groundMesh.receiveShadow = true;
            segGroup.add(groundMesh);

            // Winding river strip down the valley floor
            const riverGeo = new THREE.PlaneGeometry(24, len);
            riverGeo.rotateX(-Math.PI / 2);
            const riverMesh = new THREE.Mesh(riverGeo, MATS.water);
            riverMesh.position.set(Math.sin(index * 0.5) * 10, -5.2, zCenter);
            segGroup.add(riverMesh);

            // 2. Decorative Low-Poly Clouds High Above
            if (index % 2 === 0) {
                const cloud = createLowPolyCloud();
                cloud.position.set((Math.random() - 0.5) * 180, 62 + Math.random() * 25, zCenter + (Math.random() - 0.5) * 50);
                segGroup.add(cloud);
            }

            const obstacles = [];
            const rings = [];

            // Keep first 2 segments obstacle-free for smooth takeoff
            if (index >= 2) {
                // 3. Glowing Cyan Boost Ring
                const rx = (Math.random() - 0.5) * (CONFIG.corridorWidth * 1.15);
                const ry = 12 + Math.random() * 22;
                const rz = zCenter + (Math.random() - 0.5) * 30;

                const ringGroup = new THREE.Group();
                const torus = new THREE.Mesh(new THREE.TorusGeometry(5.8, 0.45, 8, 18), MATS.ring);
                ringGroup.add(torus);

                // Inner translucent energy field
                const discGeo = new THREE.CircleGeometry(5.4, 16);
                const discMat = new THREE.MeshBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.16, side: THREE.DoubleSide });
                ringGroup.add(new THREE.Mesh(discGeo, discMat));

                ringGroup.position.set(rx, ry, rz);
                segGroup.add(ringGroup);
                rings.push({ mesh: ringGroup, x: rx, y: ry, z: rz, r: 6.4, collected: false });

                // 4. Floating Low-Poly Asteroids & Canyon Monoliths
                const hazardCount = Math.min(5, 2 + Math.floor(index / 12));
                for (let h = 0; h < hazardCount; h++) {
                    const hx = (Math.random() - 0.5) * (CONFIG.corridorWidth * 1.6);
                    const hy = 7 + Math.random() * 34;
                    const hz = zCenter + (Math.random() - 0.5) * (len * 0.85);

                    // Ensure hazard doesn't block the boost ring
                    if (Math.hypot(hx - rx, hy - ry, hz - rz) < 15) continue;

                    const isPillar = Math.random() > 0.55;
                    if (isPillar) {
                        // Tall low-poly canyon spire rising from valley floor
                        const hHeight = 16 + Math.random() * 24;
                        const rad = 2.6 + Math.random() * 2.2;
                        const spireGeo = new THREE.ConeGeometry(rad, hHeight, 6);
                        const spire = new THREE.Mesh(spireGeo, MATS.asteroid);
                        spire.position.set(hx, -6 + hHeight * 0.5, hz);
                        spire.castShadow = true;
                        segGroup.add(spire);
                        obstacles.push({ type: 'pillar', x: hx, z: hz, topY: -6 + hHeight, r: rad * 0.78 });
                    } else {
                        // Floating angular low-poly asteroid with glowing red crystal core
                        const rad = 2.5 + Math.random() * 2.6;
                        const astGeo = new THREE.DodecahedronGeometry(rad, 0);
                        const ast = new THREE.Mesh(astGeo, Math.random() > 0.3 ? MATS.asteroid : MATS.crystal);
                        ast.position.set(hx, hy, hz);
                        ast.rotation.set(Math.random() * 6, Math.random() * 6, Math.random() * 6);
                        ast.castShadow = true;
                        segGroup.add(ast);
                        obstacles.push({
                            type: 'sphere',
                            mesh: ast,
                            x: hx,
                            y: hy,
                            z: hz,
                            r: rad * 0.85,
                            rotSpeed: (Math.random() - 0.5) * 1.8
                        });
                    }
                }
            }

            scene.add(segGroup);
            segments.push({ index, group: segGroup, obstacles, rings });
        }

        function createLowPolyCloud() {
            const g = new THREE.Group();
            const mat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.9, flatShading: true });
            const puffs = 3 + Math.floor(Math.random() * 3);
            for (let i = 0; i < puffs; i++) {
                const m = new THREE.Mesh(new THREE.DodecahedronGeometry(4 + Math.random() * 4, 0), mat);
                m.position.set((i - 1) * 5, (Math.random() - 0.5) * 2, (Math.random() - 0.5) * 4);
                m.scale.set(1.4, 0.7, 1.1);
                g.add(m);
            }
            return g;
        }

        function resetWorld() {
            // Clear existing segments
            while (segments.length > 0) {
                const seg = segments.pop();
                scene.remove(seg.group);
                seg.group.traverse(obj => { if (obj.geometry) obj.geometry.dispose(); });
            }
            nextSegmentIndex = 0;
            for (let i = 0; i < CONFIG.visibleSegments; i++) {
                createSegment(nextSegmentIndex++);
            }
            trailPositionsL = [];
            trailPositionsR = [];
        }

        // --- PARTICLE EXPLOSION / SPARK POOL ---
        function initParticlePool() {
            const geo = new THREE.OctahedronGeometry(0.45, 0);
            for (let i = 0; i < 60; i++) {
                const mat = new THREE.MeshBasicMaterial({ color: 0x38bdf8 });
                const mesh = new THREE.Mesh(geo, mat);
                mesh.visible = false;
                scene.add(mesh);
                particles.push({ mesh, vel: new THREE.Vector3(), life: 0 });
            }
        }

        function spawnBurst(pos, colorHex, count = 14) {
            let spawned = 0;
            for (let i = 0; i < particles.length && spawned < count; i++) {
                const p = particles[i];
                if (p.life <= 0) {
                    p.life = 1.0;
                    p.mesh.position.copy(pos);
                    p.mesh.material.color.setHex(colorHex);
                    p.mesh.scale.setScalar(1.2);
                    p.mesh.visible = true;
                    p.vel.set(
                        (Math.random() - 0.5) * 38,
                        (Math.random() - 0.5) * 38,
                        (Math.random() - 0.5) * 38
                    );
                    spawned++;
                }
            }
        }

        function updateParticles(dt) {
            for (let i = 0; i < particles.length; i++) {
                const p = particles[i];
                if (p.life <= 0) continue;
                p.life -= dt * 2.2;
                if (p.life <= 0) {
                    p.mesh.visible = false;
                    continue;
                }
                p.mesh.position.addScaledVector(p.vel, dt);
                p.mesh.scale.setScalar(p.life * 1.2);
            }
        }

        // --- FLIGHT PHYSICS & COLLISIONS ---
        function updateFlight(dt) {
            const elapsed = clock.getElapsedTime();

            // Gradual endless speed progression with distance
            const progressionBonus = Math.min(48, distance * 0.0045);
            const activeBoost = (keys.boost || boostTimer > 0) && gameState === 'PLAYING';
            if (boostTimer > 0) boostTimer = Math.max(0, boostTimer - dt);

            const targetForwardSpeed = CONFIG.baseSpeed + progressionBonus + (activeBoost ? CONFIG.boostBonusSpeed : 0);
            jet.vel.z = THREE.MathUtils.lerp(jet.vel.z, -targetForwardSpeed, dt * 4);

            // Steering input (or smooth demo flight on Start screen)
            let inputX = 0;
            let inputY = 0;

            if (gameState === 'PLAYING') {
                if (keys.left) inputX -= 1;
                if (keys.right) inputX += 1;
                if (keys.up) inputY += 1;
                if (keys.down) inputY -= 1;
            } else if (gameState === 'START') {
                inputX = Math.sin(elapsed * 0.9) * 0.65;
                inputY = Math.cos(elapsed * 1.2) * 0.45;
            }

            // Smooth lateral & vertical velocity
            jet.vel.x += inputX * CONFIG.lateralAccel * dt;
            jet.vel.y += inputY * CONFIG.verticalAccel * dt;
            jet.vel.x *= Math.pow(0.015, dt);
            jet.vel.y *= Math.pow(0.015, dt);

            // Integrate position
            jet.pos.addScaledVector(jet.vel, dt);

            // Soft corridor boundaries
            if (jet.pos.x < -CONFIG.corridorWidth) {
                jet.pos.x = -CONFIG.corridorWidth;
                jet.vel.x = Math.max(0, jet.vel.x);
            } else if (jet.pos.x > CONFIG.corridorWidth) {
                jet.pos.x = CONFIG.corridorWidth;
                jet.vel.x = Math.min(0, jet.vel.x);
            }

            if (jet.pos.y < CONFIG.minAltitude) {
                jet.pos.y = CONFIG.minAltitude;
                jet.vel.y = Math.max(0, jet.vel.y);
            } else if (jet.pos.y > CONFIG.maxAltitude) {
                jet.pos.y = CONFIG.maxAltitude;
                jet.vel.y = Math.min(0, jet.vel.y);
            }

            // Jet banking & pitch attitude
            jet.targetBank = -jet.vel.x * 0.016;
            jet.targetPitch = jet.vel.y * 0.012;
            jet.currentBank = THREE.MathUtils.lerp(jet.currentBank, jet.targetBank, dt * 9);
            jet.currentPitch = THREE.MathUtils.lerp(jet.currentPitch, jet.targetPitch, dt * 9);

            // Barrel roll animation
            if (jet.barrelRolling) {
                jet.barrelRollAngle += dt * 11.5 * jet.barrelRollDir;
                if (Math.abs(jet.barrelRollAngle) >= Math.PI * 2) {
                    jet.barrelRollAngle = 0;
                    jet.barrelRolling = false;
                }
            }

            jetGroup.position.copy(jet.pos);
            jetGroup.rotation.set(jet.currentPitch, -jet.vel.x * 0.004, jet.currentBank + jet.barrelRollAngle);

            // Thruster flame scale & color pulse
            const flameScale = (activeBoost ? 1.85 : 1.0) + Math.sin(elapsed * 45) * 0.15;
            leftFlame.scale.set(1, 1, flameScale);
            rightFlame.scale.set(1, 1, flameScale);
            const flameColor = activeBoost ? 0x7dd3fc : 0x0ea5e9;
            leftFlame.material.color.setHex(flameColor);
            rightFlame.material.color.setHex(flameColor);

            // Update wingtip contrails
            jetGroup.updateMatrixWorld();
            const leftTipWorld = new THREE.Vector3(-4.3, -0.1, 1.9).applyMatrix4(jetGroup.matrixWorld);
            const rightTipWorld = new THREE.Vector3(4.3, -0.1, 1.9).applyMatrix4(jetGroup.matrixWorld);
            trailPositionsL.unshift(leftTipWorld);
            trailPositionsR.unshift(rightTipWorld);
            if (trailPositionsL.length > TRAIL_LENGTH) trailPositionsL.pop();
            if (trailPositionsR.length > TRAIL_LENGTH) trailPositionsR.pop();
            leftWingTrail.geometry.setFromPoints(trailPositionsL);
            rightWingTrail.geometry.setFromPoints(trailPositionsR);

            // Stream endless segments forward
            const frontSeg = segments[segments.length - 1];
            if (frontSeg && Math.abs(jet.pos.z - (-frontSeg.index * CONFIG.segmentLength)) < CONFIG.segmentLength * (CONFIG.visibleSegments - 2)) {
                createSegment(nextSegmentIndex++);
                const oldSeg = segments.shift();
                scene.remove(oldSeg.group);
                oldSeg.group.traverse(obj => { if (obj.geometry) obj.geometry.dispose(); });
            }

            // Check Rings & Obstacles
            if (gameState === 'PLAYING') {
                distance = Math.floor(Math.abs(jet.pos.z));
                score += Math.abs(jet.vel.z) * dt * 0.45 * multiplier;

                for (let s = 0; s < segments.length; s++) {
                    const seg = segments[s];

                    // Rotate & check boost rings
                    for (let r = 0; r < seg.rings.length; r++) {
                        const ring = seg.rings[r];
                        ring.mesh.rotation.z += dt * 1.6;
                        if (!ring.collected && Math.abs(jet.pos.z - ring.z) < 4.5) {
                            const radialDist = Math.hypot(jet.pos.x - ring.x, jet.pos.y - ring.y);
                            if (radialDist < ring.r) {
                                ring.collected = true;
                                ring.mesh.visible = false;
                                ringsCleared++;
                                multiplier = Math.min(8, multiplier + 1);
                                boostTimer = 1.6;
                                shield = Math.min(100, shield + 8);
                                score += 250 * multiplier;
                                spawnBurst(jet.pos, 0x38bdf8, 18);
                                showRingToast(250 * multiplier);
                            }
                        }
                    }

                    // Rotate asteroids & check collisions
                    for (let o = 0; o < seg.obstacles.length; o++) {
                        const obs = seg.obstacles[o];
                        if (obs.type === 'sphere' && obs.mesh) {
                            obs.mesh.rotation.x += obs.rotSpeed * dt;
                            obs.mesh.rotation.y += obs.rotSpeed * dt;
                        }

                        if (obs.hit) continue;
                        if (Math.abs(jet.pos.z - obs.z) < obs.r + 2.2) {
                            let collided = false;
                            if (obs.type === 'sphere') {
                                collided = Math.hypot(jet.pos.x - obs.x, jet.pos.y - obs.y) < (obs.r + 1.45);
                            } else if (obs.type === 'pillar') {
                                collided = (Math.hypot(jet.pos.x - obs.x) < obs.r + 1.45) && (jet.pos.y < obs.topY + 1.0);
                            }

                            if (collided) {
                                obs.hit = true;
                                if (obs.mesh) obs.mesh.visible = false;
                                shield = Math.max(0, shield - 34);
                                multiplier = 1;
                                screenShake = 0.65;
                                hitFlashTimer = 0.35;
                                spawnBurst(jet.pos, 0xf43f5e, 24);
                                if (shield <= 0) {
                                    endGame();
                                    return;
                                }
                            }
                        }
                    }
                }
            }
        }

        function triggerBarrelRoll(dir = 1) {
            if (jet.barrelRolling) return;
            jet.barrelRolling = true;
            jet.barrelRollDir = dir;
            jet.barrelRollAngle = 0;
            jet.vel.x += dir * 32;
        }

        // --- SMOOTH CHASE CAMERA ---
        function updateCamera(dt) {
            const activeBoost = (keys.boost || boostTimer > 0) && gameState === 'PLAYING';
            const targetFov = activeBoost ? 74 : baseFov;
            camera.fov = THREE.MathUtils.lerp(camera.fov, targetFov, dt * 6);
            camera.updateProjectionMatrix();

            if (cameraMode === 0) {
                // Smooth trailing action camera
                const desiredPos = new THREE.Vector3(
                    jet.pos.x * 0.72,
                    jet.pos.y + 4.4,
                    jet.pos.z + 13.5
                );
                camera.position.lerp(desiredPos, Math.min(1, dt * 10));

                if (screenShake > 0) {
                    camera.position.x += (Math.random() - 0.5) * screenShake;
                    camera.position.y += (Math.random() - 0.5) * screenShake;
                    screenShake = Math.max(0, screenShake - dt * 2.2);
                }

                const lookAtPos = new THREE.Vector3(
                    jet.pos.x * 0.92,
                    jet.pos.y + 1.2,
                    jet.pos.z - 28
                );
                camera.lookAt(lookAtPos);
                camera.rotation.z = -jet.currentBank * 0.28;
            } else {
                // High-speed nose/cockpit camera
                camera.position.set(jet.pos.x, jet.pos.y + 0.9, jet.pos.z - 1.5);
                camera.lookAt(jet.pos.x, jet.pos.y + 0.7, jet.pos.z - 45);
                camera.rotation.z = -jet.currentBank * 0.65;
            }

            // Keep directional light following jet
            dirLight.position.set(jet.pos.x + 80, 140, jet.pos.z + 60);
            dirLight.target.position.copy(jet.pos);
            dirLight.target.updateMatrixWorld();
        }

        // --- HUD & GAME STATE ---
        function updateHUD() {
            if (gameState !== 'PLAYING') return;

            document.getElementById('score-val').textContent = Math.floor(score).toLocaleString();
            document.getElementById('dist-val').textContent = distance.toLocaleString();
            document.getElementById('mult-val').textContent = multiplier;

            const speedKmh = Math.round(Math.abs(jet.vel.z) * 12.5);
            document.getElementById('speed-val').textContent = speedKmh;

            const shieldPct = Math.round(shield);
            document.getElementById('shield-pct').textContent = `${shieldPct}%`;
            const bar = document.getElementById('shield-bar');
            bar.style.width = `${shieldPct}%`;
            if (shieldPct <= 35) {
                bar.className = 'h-full bg-gradient-to-r from-rose-600 to-orange-500 transition-all duration-200';
            } else {
                bar.className = 'h-full bg-gradient-to-r from-emerald-400 to-sky-400 transition-all duration-200';
            }
        }

        function showRingToast(pts) {
            const toast = document.getElementById('ring-toast');
            toast.textContent = `BOOST RING! +${pts}`;
            toast.classList.remove('opacity-0', '-translate-y-2');
            setTimeout(() => {
                toast.classList.add('opacity-0', '-translate-y-2');
            }, 1100);
        }

        function startGame() {
            score = 0;
            distance = 0;
            shield = 100;
            multiplier = 1;
            ringsCleared = 0;
            boostTimer = 0;

            jet.pos.set(0, 18, 0);
            jet.vel.set(0, 0, -CONFIG.baseSpeed);
            jet.currentBank = 0;
            jet.currentPitch = 0;
            jet.barrelRolling = false;
            jet.barrelRollAngle = 0;

            resetWorld();

            gameState = 'PLAYING';
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('gameover-screen').classList.add('hidden');
            document.getElementById('hud').classList.remove('hidden');
            document.getElementById('touch-controls').classList.remove('hidden');
        }

        function endGame() {
            gameState = 'GAMEOVER';
            document.getElementById('hud').classList.add('hidden');
            document.getElementById('touch-controls').classList.add('hidden');
            document.getElementById('gameover-screen').classList.remove('hidden');

            document.getElementById('final-score').textContent = Math.floor(score).toLocaleString();
            document.getElementById('final-dist').textContent = `${distance.toLocaleString()}m`;
            document.getElementById('final-rings').textContent = `${ringsCleared} RINGS`;
        }

        // --- INPUTS ---
        function setupInputs() {
            window.addEventListener('keydown', e => {
                switch (e.code) {
                    case 'KeyW': case 'ArrowUp': keys.up = true; break;
                    case 'KeyS': case 'ArrowDown': keys.down = true; break;
                    case 'KeyA': case 'ArrowLeft': keys.left = true; break;
                    case 'KeyD': case 'ArrowRight': keys.right = true; break;
                    case 'Space': case 'ShiftLeft': case 'ShiftRight': keys.boost = true; break;
                    case 'KeyQ': triggerBarrelRoll(1); break;
                    case 'KeyE': triggerBarrelRoll(-1); break;
                    case 'KeyC': toggleCamera(); break;
                }
            });

            window.addEventListener('keyup', e => {
                switch (e.code) {
                    case 'KeyW': case 'ArrowUp': keys.up = false; break;
                    case 'KeyS': case 'ArrowDown': keys.down = false; break;
                    case 'KeyA': case 'ArrowLeft': keys.left = false; break;
                    case 'KeyD': case 'ArrowRight': keys.right = false; break;
                    case 'Space': case 'ShiftLeft': case 'ShiftRight': keys.boost = false; break;
                }
            });

            document.getElementById('btn-start').addEventListener('click', startGame);
            document.getElementById('btn-restart').addEventListener('click', startGame);
            document.getElementById('btn-cam').addEventListener('click', toggleCamera);

            bindTouch('t-up', 'up');
            bindTouch('t-down', 'down');
            bindTouch('t-left', 'left');
            bindTouch('t-right', 'right');
            bindTouch('t-boost', 'boost');

            const rollBtn = document.getElementById('t-roll');
            rollBtn.addEventListener('touchstart', e => {
                e.preventDefault();
                triggerBarrelRoll(keys.left ? 1 : -1);
            }, { passive: false });
        }

        function bindTouch(id, key) {
            const el = document.getElementById(id);
            const set = v => {
                keys[key] = v;
                el.classList.toggle('active', v);
            };
            el.addEventListener('touchstart', e => { e.preventDefault(); set(true); }, { passive: false });
            el.addEventListener('touchend', e => { e.preventDefault(); set(false); }, { passive: false });
            el.addEventListener('touchcancel', () => set(false));
        }

        function toggleCamera() {
            cameraMode = (cameraMode + 1) % 2;
            document.getElementById('cam-label').textContent = cameraMode === 0 ? 'Chase View' : 'Cockpit View';
            jetGroup.visible = cameraMode === 0;
        }

        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }

        function animate() {
            requestAnimationFrame(animate);
            const dt = Math.min(clock.getDelta(), 0.05);

            updateFlight(dt);
            updateParticles(dt);
            updateCamera(dt);
            updateHUD();

            renderer.render(scene, camera);
        }

        window.onload = init;
    </script>
</body>
</html>
