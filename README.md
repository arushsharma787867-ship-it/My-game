# My-game <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>3D Puzzle Game</title>
<style>
    body { margin: 0; overflow: hidden; font-family: Arial; }
    #ui {
        position: absolute;
        top: 10px;
        left: 10px;
        color: white;
        z-index: 10;
    }
    #message {
        position: absolute;
        bottom: 20px;
        left: 50%;
        transform: translateX(-50%);
        color: white;
        background: rgba(0,0,0,0.7);
        padding: 10px 20px;
    }
</style>
</head>
<body>

<div id="ui">
    ⏱ Time: <span id="time">0</span>s <br>
    ⭐ Score: <span id="score">0</span>
</div>

<div id="message">Click to start. Find the key.</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.158.0/examples/js/controls/PointerLockControls.js"></script>

<script>
let scene, camera, renderer, controls;
let door, box, key;
let hasKey = false;
let score = 0;
let time = 0;
let raycaster = new THREE.Raycaster();
let mouse = new THREE.Vector2();

init();
animate();

function init() {
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x202020);

    camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);

    renderer = new THREE.WebGLRenderer();
    renderer.setSize(window.innerWidth, window.innerHeight);
    document.body.appendChild(renderer.domElement);

    // Lighting
    const light = new THREE.PointLight(0xffffff, 1);
    light.position.set(5,5,5);
    scene.add(light);

    const ambient = new THREE.AmbientLight(0x404040);
    scene.add(ambient);

    // Floor
    const floor = new THREE.Mesh(
        new THREE.PlaneGeometry(20,20),
        new THREE.MeshStandardMaterial({color: 0x555555})
    );
    floor.rotation.x = -Math.PI/2;
    scene.add(floor);

    // Box
    box = new THREE.Mesh(
        new THREE.BoxGeometry(1,1,1),
        new THREE.MeshStandardMaterial({color: 0x888888})
    );
    box.position.set(-3,0.5,-3);
    scene.add(box);

    // Door
    door = new THREE.Mesh(
        new THREE.BoxGeometry(2,3,0.2),
        new THREE.MeshStandardMaterial({color: 0x552200})
    );
    door.position.set(4,1.5,-5);
    scene.add(door);

    // Key (hidden)
    key = new THREE.Mesh(
        new THREE.BoxGeometry(0.3,0.3,0.3),
        new THREE.MeshStandardMaterial({color: 0xffff00})
    );
    key.position.set(-3,1.5,-3);
    key.visible = false;
    scene.add(key);

    // Controls
    controls = new THREE.PointerLockControls(camera, document.body);
    document.body.addEventListener('click', () => {
        controls.lock();
        document.getElementById("message").innerText = "Explore and solve the puzzle.";
    });

    scene.add(controls.getObject());

    camera.position.set(0,1.6,5);

    // Movement
    const keys = {};
    document.addEventListener('keydown', e => keys[e.code] = true);
    document.addEventListener('keyup', e => keys[e.code] = false);

    function move() {
        const speed = 0.1;
        if (keys['KeyW']) controls.moveForward(speed);
        if (keys['KeyS']) controls.moveForward(-speed);
        if (keys['KeyA']) controls.moveRight(-speed);
        if (keys['KeyD']) controls.moveRight(speed);
    }

    setInterval(move, 16);

    // Click interaction
    document.addEventListener('mousedown', onClick);

    // Timer
    setInterval(() => {
        time++;
        document.getElementById("time").innerText = time;
    }, 1000);
}

function onClick(event) {
    mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
    mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;

    raycaster.setFromCamera(mouse, camera);
    const intersects = raycaster.intersectObjects([box, door, key]);

    if (intersects.length > 0) {
        const obj = intersects[0].object;

        if (obj === box) {
            key.visible = true;
            updateMessage("A key appeared!");
        }

        if (obj === key) {
            hasKey = true;
            key.visible = false;
            score += 50;
            updateMessage("You picked up the key!");
        }

        if (obj === door) {
            if (hasKey) {
                score += 100;
                updateMessage("🎉 You escaped!");
            } else {
                updateMessage("Door is locked.");
            }
        }

        document.getElementById("score").innerText = score;
    }
}

function updateMessage(msg) {
    document.getElementById("message").innerText = msg;
}

function animate() {
    requestAnimationFrame(animate);
    renderer.render(scene, camera);
}
</script>

</body>
</html>
