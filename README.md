# Game
// 自機の初期位置
let player = {
    x: 200,
    y: 400,
    size: 20
};

// 自機を描く（三角形）
function drawPlayer(ctx) {
    ctx.fillStyle = "cyan";
    ctx.beginPath();
    ctx.moveTo(player.x, player.y - player.size);      // 上
    ctx.lineTo(player.x - player.size, player.y + player.size); // 左下
    ctx.lineTo(player.x + player.size, player.y + player.size); // 右下
    ctx.closePath();
    ctx.fill();
}

// 自機を動かす（ドラッグ位置に追従）
function updatePlayer(touchX, touchY) {
    if (touchX !== null) {
        player.x = touchX;
        player.y = touchY;
    }
}
let touchX = null;
let touchY = null;

canvas.addEventListener("touchmove", (e) => {
    const rect = canvas.getBoundingClientRect();
    const t = e.touches[0];
    touchX = t.clientX - rect.left;
    touchY = t.clientY - rect.top;
});
function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    updatePlayer(touchX, touchY);
    drawPlayer(ctx);

    requestAnimationFrame(gameLoop);
}

gameLoop();
