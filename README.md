<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <title>Man Engine Alpha 1.0 - Ultimate Integration</title>
    <style>
        body { margin: 0; overflow: hidden; background-color: #000; }
        #info { position: absolute; top: 20px; left: 20px; color: white; font-family: sans-serif; pointer-events: none; background: rgba(0,0,0,0.5); padding: 15px; border-radius: 8px; }
    </style>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/loaders/GLTFLoader.js"></script>
</head>
<body>
    <div id="info">Man Engine Alpha 1.0 | PBR 引擎渲染中</div>
<script>
    window.onload = () => {
        // 1. 初始化引擎基礎
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x87CEEB);
        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap; // 軟陰影
        renderer.outputEncoding = THREE.sRGBEncoding;     // PBR 色彩修正
        document.body.appendChild(renderer.domElement);
        const controls = new THREE.OrbitControls(camera, renderer.domElement);

        // 2. 紋理材質與環境光
        const loader = new THREE.TextureLoader();
        const woodTex = loader.load('https://threejs.org/examples/textures/hardwood2_diffuse.jpg');
        const grassTex = loader.load('https://threejs.org/examples/textures/terrain/grasslight-big.jpg');
        
        const sun = new THREE.DirectionalLight(0xffaa55, 1.8);
        sun.position.set(10, 20, 10);
        sun.castShadow = true;
        scene.add(sun, new THREE.AmbientLight(0x404060, 0.6));

        // 3. 場景物件：地面、水面、建築、船與樹
        const floor = new THREE.Mesh(new THREE.PlaneGeometry(100, 100), new THREE.MeshStandardMaterial({ map: grassTex }));
        floor.rotation.x = -Math.PI / 2;
        floor.receiveShadow = true;
        scene.add(floor);

        const water = new THREE.Mesh(new THREE.PlaneGeometry(50, 50, 64, 64), new THREE.MeshStandardMaterial({ color: 0x006994, transparent: true, opacity: 0.7 }));
        water.rotation.x = -Math.PI / 2;
        water.position.set(-20, 0.1, 0);
        scene.add(water);

        const house = new THREE.Mesh(new THREE.BoxGeometry(4, 4, 4), new THREE.MeshStandardMaterial({ map: woodTex }));
        house.position.set(8, 2, 8);
        house.castShadow = true;
        scene.add(house);

        const boat = new THREE.Mesh(new THREE.BoxGeometry(2, 0.8, 4), new THREE.MeshStandardMaterial({ color: 0x5D4037 }));
        boat.position.set(-20, 0.4, 0);
        scene.add(boat);

        // 4. 物理模擬 (石頭)
        const stone = new THREE.Mesh(new THREE.SphereGeometry(0.8), new THREE.MeshStandardMaterial({ color: 0x888888 }));
        stone.position.set(0, 15, 0);
        stone.castShadow = true;
        scene.add(stone);

        // 5. 模型載入器 (Sonic .glb 預留位)
        const gltfLoader = new THREE.GLTFLoader();
        gltfLoader.load('./sonic.glb', (gltf) => {
            const sonic = gltf.scene;
            sonic.position.set(0, 0, 0);
            sonic.scale.set(2, 2, 2);
            sonic.traverse(n => { if(n.isMesh) n.castShadow = true; });
            scene.add(sonic);
        });

        // 6. 動畫循環 (物理 + 波浪)
        camera.position.set(20, 15, 20);
        let velocity = 0, time = 0;
        function animate() {
            requestAnimationFrame(animate);
            time += 0.05;
            
            // 物理彈跳
            velocity -= 0.02;
            stone.position.y += velocity;
            if(stone.position.y < 0.8) { velocity = 0.4; }

            // 水面波動
            const pos = water.geometry.attributes.position.array;
            for(let i=0; i<pos.length; i+=3) pos[i+2] = Math.sin(pos[i]*0.2 + time) * 0.2;
            water.geometry.attributes.position.needsUpdate = true;
            boat.position.y = 0.4 + Math.sin(time) * 0.2;

            controls.update();
            renderer.render(scene, camera);
        }
        animate();
    };
</script>
</body>
</html>
