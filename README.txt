
Dinosaurs WebAR - Footprint Tracker
----------------------------------

How to use:
1. Open index.html on a mobile device (Chrome on Android, Safari on iOS).
2. Allow camera permissions when prompted.
3. Point the camera at the printed footprints:
   - red.png -> T-Rex
   - blue.png -> Brachiosaurus
   - green.png -> Stegosaurus
4. Tap a dinosaur to make it 'roar' and hop.
5. Use '화면캡처' to download a screenshot.

Files included:
- index.html  -> main WebAR page
- red.png, blue.png, green.png -> marker images (from user)
- Models are loaded remotely (KhronosSample models).

Features implemented:
1) 등장 애니메이션 (scale up with bounce)
2) 포효(사운드) - procedural WebAudio 'roar' on tap
3) 터치 상호작용 (tap to hop + roar)
4) 공룡이 발자국에서 걸어나오는(앞으로 이동) 연출
5) 간단한 그림자(반투명 plane)로 바닥감 부여
6) 화면캡처(다운로드) 버튼
7) Reset 버튼 (페이지 리로드)

Deploy to GitHub Pages:
1. Create a new GitHub repo (public).
2. Upload all files from this folder to the repo root.
3. In repository settings -> Pages, set source to 'main branch' and root '/'.
4. Wait a minute and open: https://<your-username>.github.io/<repo-name>/index.html

Notes:
- AR.js NFT tracking requires clear printed markers and decent lighting.
- If models don't appear, try moving phone closer/farther and ensure camera has permission.
- For highest fidelity shadows and animated glTF clips, replace remote models with animated GLB files that contain skeletal animations.
