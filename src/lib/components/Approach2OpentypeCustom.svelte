<script lang="ts">
	import { onMount } from 'svelte';
	import * as THREE from 'three';
	import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
	import * as opentype from 'opentype.js';

	let container: HTMLDivElement;
	let text = $state('JOYJA');
	let fontSize = $state(80);
	let updateTextCallback: ((newText: string) => void) | null = null;

	// Watch for text changes at component level
	$effect(() => {
		if (updateTextCallback) {
			updateTextCallback(text);
		}
	});

	onMount(() => {
		// Scene setup
		const scene = new THREE.Scene();
		scene.background = new THREE.Color(0x222222);

		// Camera
		const camera = new THREE.PerspectiveCamera(
			75,
			container.clientWidth / container.clientHeight,
			0.1,
			1000
		);
		camera.position.set(0, 0, 5);

		// Renderer
		const renderer = new THREE.WebGLRenderer({ antialias: true });
		renderer.setSize(container.clientWidth, container.clientHeight);
		container.appendChild(renderer.domElement);

		// Controls
		const controls = new OrbitControls(camera, renderer.domElement);
		controls.enableDamping = true;

		// Lighting
		const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
		scene.add(ambientLight);

		const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
		directionalLight.position.set(5, 5, 5);
		scene.add(directionalLight);

		let textGroup: THREE.Group | null = null;
		let nameplateMesh: THREE.Mesh | null = null;
		let debugLines: THREE.LineSegments | null = null;

		// Load font with opentype.js
		opentype.load('https://cdn.jsdelivr.net/npm/opentype.js@1.3.4/fonts/Roboto-Black.ttf', (err, font) => {
			if (err || !font) {
				console.error('Failed to load font:', err);
				return;
			}

			function updateText(newText: string) {
					// Remove old meshes
					if (textGroup) scene.remove(textGroup);
					if (nameplateMesh) scene.remove(nameplateMesh);
					if (debugLines) scene.remove(debugLines);

					textGroup = new THREE.Group();

					// Get font metrics
					const scale = fontSize / font.unitsPerEm;
					let xOffset = 0;
					const glyphs = [];
					const positions = [];

					// Calculate positions with kerning
					for (let i = 0; i < newText.length; i++) {
						const glyph = font.charToGlyph(newText[i]);
						const glyphWidth = glyph.advanceWidth || 0;

						// Get kerning with next character
						let kerning = 0;
						if (i < newText.length - 1) {
							const nextGlyph = font.charToGlyph(newText[i + 1]);
							kerning = font.getKerningValue(glyph, nextGlyph);
						}

						glyphs.push(glyph);
						positions.push(xOffset);

						xOffset += (glyphWidth + kerning) * scale;
					}

					// Center the text
					const totalWidth = xOffset;
					const centerOffset = -totalWidth / 2;

					// Create geometry for each glyph
					glyphs.forEach((glyph, i) => {
						const path = glyph.getPath(0, 0, fontSize);

						// Convert opentype path to Three.js shape
						const shape = new THREE.Shape();
						let firstPoint = true;

						path.commands.forEach((cmd) => {
							if (cmd.type === 'M') {
								if (firstPoint) {
									shape.moveTo(cmd.x, -cmd.y); // Flip Y axis
									firstPoint = false;
								} else {
									shape.moveTo(cmd.x, -cmd.y);
								}
							} else if (cmd.type === 'L') {
								shape.lineTo(cmd.x, -cmd.y);
							} else if (cmd.type === 'C') {
								shape.bezierCurveTo(
									cmd.x1,
									-cmd.y1,
									cmd.x2,
									-cmd.y2,
									cmd.x,
									-cmd.y
								);
							} else if (cmd.type === 'Q') {
								shape.quadraticCurveTo(
									cmd.x1,
									-cmd.y1,
									cmd.x,
									-cmd.y
								);
							} else if (cmd.type === 'Z') {
								shape.closePath();
							}
						});

						// Extrude settings for better topology control
						const extrudeSettings = {
							depth: 20, // Extrusion depth
							bevelEnabled: true,
							bevelThickness: 2,
							bevelSize: 1,
							bevelSegments: 3,
							curveSegments: 12 // More segments for smoother curves
						};

						const geometry = new THREE.ExtrudeGeometry(shape, extrudeSettings);

						// Position the glyph
						geometry.translate(positions[i] + centerOffset, 0, 0);

						const material = new THREE.MeshStandardMaterial({
							color: 0xff8844,
							metalness: 0.3,
							roughness: 0.4
						});

						const mesh = new THREE.Mesh(geometry, material);
						textGroup.add(mesh);
					});

					// Scale down to fit viewport
					textGroup.scale.set(0.01, 0.01, 0.01);
					scene.add(textGroup);

					// Create debug visualization showing kerning
					const debugGeometry = new THREE.BufferGeometry();
					const debugPositions = [];
					const debugColors = [];

					for (let i = 0; i < positions.length; i++) {
						const x = (positions[i] + centerOffset) * 0.01;
						// Vertical line showing glyph position
						debugPositions.push(x, -0.8, 0.25);
						debugPositions.push(x, 0.8, 0.25);
						debugColors.push(0, 1, 1, 0, 1, 1);

						// Horizontal line showing kerning
						if (i < positions.length - 1) {
							const nextX = (positions[i + 1] + centerOffset) * 0.01;
							debugPositions.push(x, -0.9, 0.25);
							debugPositions.push(nextX, -0.9, 0.25);
							debugColors.push(1, 1, 0, 1, 1, 0);
						}
					}

					debugGeometry.setAttribute(
						'position',
						new THREE.Float32BufferAttribute(debugPositions, 3)
					);
					debugGeometry.setAttribute(
						'color',
						new THREE.Float32BufferAttribute(debugColors, 3)
					);

					const debugMaterial = new THREE.LineBasicMaterial({
						vertexColors: true,
						linewidth: 2
					});
					debugLines = new THREE.LineSegments(debugGeometry, debugMaterial);
					scene.add(debugLines);

					// Create nameplate base
					const plateWidth = totalWidth * 0.01 + 0.8;
					const plateHeight = 1.6;
					const plateDepth = 0.15;

					const plateGeometry = new THREE.BoxGeometry(plateWidth, plateHeight, plateDepth);
					const plateMaterial = new THREE.MeshStandardMaterial({
						color: 0x333333,
						metalness: 0.6,
						roughness: 0.2
					});
					nameplateMesh = new THREE.Mesh(plateGeometry, plateMaterial);
					nameplateMesh.position.set(0, 0, -plateDepth / 2 - 0.1);
					scene.add(nameplateMesh);
				}

			// Initial text
			updateText(text);

			// Set up callback for reactive updates
			updateTextCallback = updateText;
		});

		// Animation loop
		function animate() {
			requestAnimationFrame(animate);
			controls.update();
			renderer.render(scene, camera);
		}
		animate();

		// Handle resize
		function handleResize() {
			camera.aspect = container.clientWidth / container.clientHeight;
			camera.updateProjectionMatrix();
			renderer.setSize(container.clientWidth, container.clientHeight);
		}
		window.addEventListener('resize', handleResize);

		// Cleanup
		return () => {
			updateTextCallback = null;
			window.removeEventListener('resize', handleResize);
			renderer.dispose();
			controls.dispose();
		};
	});
</script>

<div class="wrapper">
	<div class="controls">
		<h3>Approach 2: Opentype.js + Custom Geometry</h3>
		<p class="description">
			Uses opentype.js to parse font files directly and extract glyph paths with accurate kerning.
			Creates ExtrudeGeometry from font outlines.
		</p>
		<div class="input-group">
			<label for="text2">Text:</label>
			<input id="text2" type="text" bind:value={text} maxlength="20" />
		</div>
		<div class="info">
			<strong>Kerning Visualization:</strong>
			<ul>
				<li><span class="cyan">Cyan lines</span> = Glyph positions</li>
				<li><span class="yellow">Yellow lines</span> = Kerning spacing</li>
			</ul>
		</div>
		<div class="pros-cons">
			<div class="pros">
				<strong>Pros:</strong>
				<ul>
					<li>Direct font file parsing (.ttf/.otf)</li>
					<li>Accurate kerning extraction</li>
					<li>Full control over geometry</li>
					<li>Access to all font metrics</li>
				</ul>
			</div>
			<div class="cons">
				<strong>Cons:</strong>
				<ul>
					<li>More complex implementation</li>
					<li>Manual path-to-geometry conversion</li>
					<li>Need to handle edge cases</li>
				</ul>
			</div>
		</div>
	</div>
	<div class="viewport" bind:this={container}></div>
</div>

<style>
	.wrapper {
		display: flex;
		gap: 1rem;
		height: 600px;
		border: 1px solid #444;
		border-radius: 8px;
		overflow: hidden;
		background: #1a1a1a;
	}

	.controls {
		flex: 0 0 300px;
		padding: 1.5rem;
		background: #2a2a2a;
		overflow-y: auto;
	}

	.viewport {
		flex: 1;
		position: relative;
	}

	h3 {
		margin: 0 0 0.5rem 0;
		color: #ff8844;
		font-size: 1.2rem;
	}

	.description {
		margin: 0 0 1rem 0;
		color: #aaa;
		font-size: 0.9rem;
		line-height: 1.4;
	}

	.input-group {
		margin-bottom: 1rem;
	}

	label {
		display: block;
		margin-bottom: 0.5rem;
		color: #ddd;
		font-weight: 500;
	}

	input {
		width: 100%;
		padding: 0.5rem;
		background: #1a1a1a;
		border: 1px solid #444;
		border-radius: 4px;
		color: #fff;
		font-size: 1rem;
	}

	input:focus {
		outline: none;
		border-color: #ff8844;
	}

	.info {
		margin: 1rem 0;
		padding: 1rem;
		background: #1a1a1a;
		border-radius: 4px;
		font-size: 0.85rem;
	}

	.info strong {
		color: #fff;
		display: block;
		margin-bottom: 0.5rem;
	}

	.info ul {
		margin: 0;
		padding-left: 1.5rem;
		color: #ccc;
	}

	.info li {
		margin-bottom: 0.25rem;
	}

	.cyan {
		color: #00ffff;
		font-weight: bold;
	}

	.yellow {
		color: #ffff00;
		font-weight: bold;
	}

	.pros-cons {
		margin-top: 1.5rem;
		font-size: 0.85rem;
	}

	.pros,
	.cons {
		margin-bottom: 1rem;
	}

	.pros strong {
		color: #44ff88;
	}

	.cons strong {
		color: #ff8844;
	}

	ul {
		margin: 0.5rem 0 0 0;
		padding-left: 1.5rem;
		color: #ccc;
	}

	li {
		margin-bottom: 0.25rem;
	}
</style>
