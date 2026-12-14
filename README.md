# Sky Obby 3D — versão reparada

## Publicação no GitHub Pages
1. Extraia o ZIP.
2. Envie `index.html`, `manifest.json`, `sw.js` e a pasta `icons` para a raiz de um repositório.
3. No GitHub, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, `main` e `/ (root)`.
5. Abra o endereço publicado no celular.

## Controles
- Celular: joystick esquerdo para mover; arraste o lado direito para girar a câmera; botões PULAR e DASH.
- Computador: WASD/setas, mouse para câmera, Espaço para pular e Shift para dash.
- Há pulo duplo, checkpoints, fases e salvamento local de progresso.

## Observações
Esta é uma reconstrução jogável baseada no que estava presente no HTML enviado: nome, tema urbano, parkour 3D, foco mobile, câmera, pulo duplo, dash, fases, checkpoints e salvamento. O arquivo original tinha grandes trechos substituídos por `<!-- ... existing code ... -->`, então não era possível recuperar literalmente as partes ausentes. A aparência e os sistemas foram aproximados, sem acesso ao código perdido.

O multiplayer por salas/código não foi implementado: partidas online reais exigem um servidor/backend, que não estava incluído no arquivo recebido.
O jogo carrega Three.js de uma CDN, portanto precisa de internet na primeira abertura e para carregar o motor 3D.
