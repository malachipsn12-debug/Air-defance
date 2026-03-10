[Air defence.html](https://github.com/user-attachments/files/25859006/Air.defence.html)
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Air Defense Command</title>
<style>
html,body{margin:0;padding:0;overflow:hidden;background:#0b0f1a;color:white;font-family:Arial}
canvas{display:block;background:linear-gradient(#4db8ff 70%, #3b7a2a 70%)}
#hud,#shop{position:absolute;left:10px;background:rgba(0,0,0,0.6);padding:10px;border-radius:10px}
#hud{top:10px}
#shop{bottom:10px}
button{margin:4px;padding:10px 14px;font-weight:bold;border:none;border-radius:8px;background:#ff9800;cursor:pointer}
button:hover{background:#ffc04d}
#menu,#deathScreen,#combineMenu,#upgradeMenu{position:absolute;inset:0;display:none;align-items:center;justify-content:center;flex-direction:column;background:rgba(0,0,0,0.75);z-index:10}
</style>
</head>
<body>

<canvas id="game"></canvas>

<div id="menu">
  <h1>ðŸ›¡ï¸ Air Defense Command</h1>
  <button onclick="startGame()">Start</button>
</div>

<div id="deathScreen">
  <h1>ðŸ’€ Base Destroyed</h1>
  <button onclick="resetGame()">Reset</button>
</div>

<div id="combineMenu">
  <h2>Units Combined!</h2>
  <button onclick="closeCombineMenu()">OK</button>
</div>

<div id="upgradeMenu">
  <h2>Choose Upgrade</h2>
  <button onclick="applyUpgrade('double')">Extra Bullet (+1)</button>
  <button onclick="applyUpgrade('speed')">Faster Bullet Speed</button>
  <button onclick="applyUpgrade('rate')">Fire Rate Boost</button>
</div>

<div id="hud">
  <div id="coins">Coins: 0</div>

  <div id="cps">(0 / sec)</div>
  <div id="hp">Base HP: 100</div>
  <div id="kills">Kills: 0</div>
</div>

<div id="shop">
  <button id="buyMinerBtn" onclick="buyMiner()">Buy Miner (20)</button>
  <button onclick="buyMiniTurret()">Buy Mini Turret (30)</button>
  <button onclick="buyMissileTruck()">Buy Missile Launcher (40)</button>
  <button onclick="buyAutoAim()">Buy Auto-Aim (50)</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let W,H,groundY,skyLimit;

function resize(){
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight;
  groundY = H-80;
  skyLimit = groundY - 20;
}
window.addEventListener("resize",resize);
resize();

let gameRunning=false;
let coins=0, miners=1, baseHP=100, kills=0;
let coinsPerSecond=1;
let minerCost=20;
let gameTimeMs=0;

let mouse={x:0,y:0};
canvas.addEventListener("mousemove",e=>{
  const rect=canvas.getBoundingClientRect();
  mouse.x=e.clientX-rect.left;
  mouse.y=e.clientY-rect.top;
});

let planes=[], bullets=[], missiles=[], turrets=[], missileTrucks=[];
let pendingUpgradeUnit=null;
const MAX_TURRET_LEVEL=5;

let mainTower={
  x:35,
  y:groundY-70,
  fireRate:350,
  damage:18,
  lastShot:0,
  auto:false,
  angle:-0.35
};

document.getElementById("menu").style.display="flex";

function startGame(){
  document.getElementById("menu").style.display="none";
  resetGame(true);
  gameTimeMs=0;
  gameRunning=true;
}

function resetGame(skip){
  coins=0; miners=1; baseHP=100; kills=0;
  minerCost=20;
  gameTimeMs=0;
  planes=[]; bullets=[]; missiles=[]; turrets=[]; missileTrucks=[];
  pendingUpgradeUnit=null;
  mainTower.auto=false;
  document.getElementById("combineMenu").style.display="none";
  document.getElementById("upgradeMenu").style.display="none";
  if(!skip){
    document.getElementById("deathScreen").style.display="none";
    document.getElementById("menu").style.display="flex";
  }
}

setInterval(()=>{
  if(gameRunning){
    coins+=miners;
    coinsPerSecond=miners;
  }
},1000);

// ===== SHOP =====
function buyMiner(){
  if(coins>=minerCost){
    coins-=minerCost;
    miners++;
    minerCost=Math.ceil(minerCost*1.18+2);
  }
}
function buyAutoAim(){
  if(coins>=50 && !mainTower.auto){
    coins-=50;
    mainTower.auto=true;
  }
}
function buyMiniTurret(){
  if(coins>=30){
    coins-=30;
    turrets.push(createUnit(getNextSpawnX('turret'), groundY, 'turret'));
    checkCombine(turrets,{maxLevel:MAX_TURRET_LEVEL,showUpgrade:true});
  }
}
function buyMissileTruck(){
  if(coins>=40){
    coins-=40;
    missileTrucks.push(createUnit(getNextSpawnX('missile'), groundY, 'missile'));
    checkCombine(missileTrucks,{maxLevel:5,showUpgrade:false});
  }
}

function getUnitWidth(unitType, level=1){
  if(unitType==='missile') return 50 + level*10;
  return 20 + level*6;
}

function isSpawnSpotFree(x, unitType){
  const myHalf=getUnitWidth(unitType)/2;
  for(let u of [...turrets, ...missileTrucks]){
    const otherHalf=getUnitWidth(u.type, u.level)/2;
    if(Math.abs(u.x-x) < myHalf + otherHalf + 28) return false;
  }
  return true;
}

function getNextSpawnX(unitType){
  const startX=120;
  const endX=Math.max(startX+20, W-60);
  for(let x=startX; x<=endX; x+=22){
    if(isSpawnSpotFree(x, unitType)) return x;
  }
  return endX;
}
function createUnit(x,y,type){
  const unit = {
    x,y,type,
    level:1,
    size:1,
    fireRate: type==='turret'?500:2500,
    lastShot:0,
    bullets:1,
    bulletSpeed: type==='turret'?10:0,
    damage: type==='turret'?10:20,
    doubleUpgrades:0,
    speedUpgrades:0,
    rateUpgrades:0,
    angle:0
  };
  if(type==='turret') applyTurretLevelStats(unit);
  if(type==='missile') applyMissileLevelStats(unit);
  return unit;
}

function applyTurretLevelStats(t){
  if(t.type!=='turret') return;
  if(t.level===1){
    t.damage=10; t.fireRate=500; t.bullets=1; t.bulletSpeed=10;
  }else if(t.level===2){
    t.damage=15; t.fireRate=420; t.bullets=1; t.bulletSpeed=10;
  }else if(t.level===3){
    t.damage=15; t.fireRate=420; t.bullets=2; t.bulletSpeed=10;
  }else if(t.level===4){
    t.damage=20; t.fireRate=420; t.bullets=2; t.bulletSpeed=13;
  }else{
    t.damage=25; t.fireRate=380; t.bullets=3; t.bulletSpeed=13;
  }
}


function applyMissileLevelStats(m){
  if(m.type!=='missile') return;
  if(m.level===1){
    m.damage=25; m.fireRate=2500; m.bullets=1;
  }else if(m.level===2){
    m.damage=25; m.fireRate=1850; m.bullets=1;
  }else if(m.level===3){
    m.damage=25; m.fireRate=1850; m.bullets=2;
  }else if(m.level===4){
    m.damage=50; m.fireRate=1750; m.bullets=2;
  }else{
    m.damage=50; m.fireRate=1600; m.bullets=4;
  }
}
// ===== COMBINE SYSTEM =====
function checkCombine(arr, opts={}){
  const maxLevel = opts.maxLevel || 3;
  const showUpgrade = !!opts.showUpgrade;
  let mergedAny=false;
  let mergedThisPass=true;

  while(mergedThisPass){
    mergedThisPass=false;
    for(let lvl=1; lvl<maxLevel; lvl++){
      let same = arr.filter(u=>u.level===lvl);
      if(same.length>=2){
        let a=same[0], b=same[1];
        arr.splice(arr.indexOf(a),1);
        arr.splice(arr.indexOf(b),1);

        let newUnit=createUnit(a.x,a.y,a.type);
        newUnit.level=lvl+1;
        newUnit.size=lvl+1;

        if(newUnit.type==='turret'){
          applyTurretLevelStats(newUnit);
        }else{
          applyMissileLevelStats(newUnit);
        }

        arr.push(newUnit);
        mergedAny=true;
        mergedThisPass=true;

        if(showUpgrade && newUnit.type==='turret'){
          pendingUpgradeUnit=newUnit;
        }else{
          pendingUpgradeUnit=null;
        }
        break;
      }
    }
  }

  if(mergedAny){
    document.getElementById("combineMenu").style.display="flex";
  }
  return mergedAny;
}

function closeCombineMenu(){
  document.getElementById("combineMenu").style.display="none";
  pendingUpgradeUnit=null;
}

function applyUpgrade(type){
  // Combining now defines turret stats by level; upgrades are disabled.
  document.getElementById("upgradeMenu").style.display="none";
  if(!pendingUpgradeUnit) return;
  pendingUpgradeUnit=null;
}

// ===== ENEMIES =====
let spawnTimer=0;
function getLaneY(i,total){
  const top=60;
  const bottom=Math.max(top+40, skyLimit-30);
  const gap=(bottom-top)/Math.max(1,total-1);
  return top + i*gap;
}

function spawnPlane(){
  if(gameTimeMs>=120000){
    const laneCount=4;
    const lane=Math.floor(Math.random()*laneCount);
    const laneColors=["#ff5a4f","#ff9f1c","#f4d35e","#9b5de5"];
    const laneHp=[70,100,130,160];
    planes.push({
      x:W+60,
      y:getLaneY(lane,laneCount),
      lane,
      hp:laneHp[lane],
      speed:1.2,
      color:laneColors[lane]
    });
  }else{
    planes.push({
      x:W+60,
      y:40+Math.random()*(skyLimit-80),
      hp:50,
      speed:1.6,
      color:"#e6e6e6"
    });
  }
}

function findNearestPlane(x,y){
  let best=null, dist=Infinity;
  for(let p of planes){
    if(p.x > x){
      let d=Math.hypot(p.x-x,p.y-y);
      if(d<dist){dist=d; best=p;}
    }
  }
  return best;
}

function findBestTurretTarget(t){
  let best=null, score=Infinity;
  for(let p of planes){
    if(p.dead) continue;
    let d=Math.hypot(p.x-t.x,p.y-t.y);
    let laneBias=(p.x<220)?-80:0;
    let s=d+laneBias;
    if(s<score){score=s; best=p;}
  }
  return best;
}


function findBestMissileTarget(x,y){
  let best=null, score=Infinity;
  for(let p of planes){
    if(p.dead) continue;
    let d=Math.hypot(p.x-x,p.y-y);
    let s=d + p.x*0.22;
    if(s<score){score=s; best=p;}
  }
  return best;
}

function selectMissileTargets(shooterX, shooterY, count, avoidCounts, reservedCounts){
  const picks=[];
  const alive=planes.filter(p=>!p.dead);
  if(alive.length===0) return picks;

  // Greedy pick: prefer higher HP and farther-right planes, and avoid turret-targeted or already-reserved ones.
  for(let i=0;i<count;i++){
    let best=null, bestScore=Infinity;
    for(let p of alive){
      if(p.dead) continue;
      const d=Math.hypot(p.x-shooterX,p.y-shooterY);
      const avoid=(avoidCounts && avoidCounts.get(p)) ? avoidCounts.get(p) : 0;
      const used=(reservedCounts && reservedCounts.get(p)) ? reservedCounts.get(p) : 0;

      // Lower is better
      const s = d
        - (p.x*0.22)          // prefer farther right so it doesn't die before impact
        - ((p.hp||0)*0.8)     // prefer high HP targets for missiles
        + used*220            // spread missiles across different planes
        + avoid*320;          // strongly avoid planes already being focused by turrets

      if(s<bestScore){ bestScore=s; best=p; }
    }

    if(!best) break;
    picks.push(best);
    if(reservedCounts){
      reservedCounts.set(best, (reservedCounts.get(best)||0) + 1);
    }
  }

  return picks;
}
function getLeadAimPoint(shooterX, shooterY, target, projectileSpeed){
  const dist=Math.hypot(target.x-shooterX,target.y-shooterY);
  const tLead=dist/Math.max(1,projectileSpeed);
  const leadX=target.x - target.speed*tLead*0.9;
  return {
    x: Math.max(60, Math.min(W-10, leadX)),
    y: Math.max(20, Math.min(skyLimit-10, target.y))
  };
}

// ===== SHOOTING (NO JITTER VERSION) =====
function shootBullet(x,y,target,speed=10,angleOffset=0,damage=1){
  let angle = Math.atan2(target.y - y, target.x - x) + angleOffset;
  bullets.push({
    x,y,
    vx: Math.cos(angle)*speed,
    vy: Math.sin(angle)*speed,
    damage
  });
}
function shootMissile(x,y,target,damage=20,angleOffset=0){
  let angle = Math.atan2(target.y - y, target.x - x) + angleOffset;
  let speed = 5;
  missiles.push({
    x,y,
    vx: Math.cos(angle)*speed,
    vy: Math.sin(angle)*speed,
    damage
  });
}



function getBarrelTip(baseX, baseY, angle, barrelLength){
  return {
    x: baseX + Math.cos(angle) * barrelLength,
    y: baseY + Math.sin(angle) * barrelLength
  };
}

// ===== UPDATE =====
function update(dt){
  if(!gameRunning) return;

  gameTimeMs+=dt;
  spawnTimer+=dt;
  const spawnDelay=Math.max(650, 2400 - Math.min(1500, gameTimeMs*0.008));
  if(spawnTimer>spawnDelay){
    const spawnCount=gameTimeMs>=180000 ? 2 : 1;
    for(let i=0;i<spawnCount;i++) spawnPlane();
    spawnTimer=0;
  }

  planes.forEach(p=>{
    p.x-=p.speed;
    if(p.y>skyLimit-10) p.y=skyLimit-10;
    if(p.x<40){
      baseHP-=5;
      p.dead=true;
    }
  });

  let now=Date.now();
  const turretTargetCounts=new Map();
  const missileReservedCounts=new Map();

  // MAIN TOWER
  const autoSkill=Math.min(1,gameTimeMs/240000);
  const autoFireRate=Math.max(120, mainTower.fireRate - autoSkill*140);
  if(now-mainTower.lastShot>(mainTower.auto ? autoFireRate : mainTower.fireRate)){
    const pivotX=mainTower.x+5;
    const pivotY=mainTower.y-24; // draw pivot (y-30 + 6)

    if(mainTower.auto){
      let t=findNearestPlane(pivotX,pivotY);
      if(t){
        const dist=Math.hypot(t.x-pivotX,t.y-pivotY);
        const leadX=t.x - t.speed*(dist/12)*(0.65 + autoSkill*0.45);
        const aim={x:leadX,y:t.y};
        const angle=Math.atan2(aim.y-pivotY,aim.x-pivotX);
        mainTower.angle=angle;
        let muzzle=getBarrelTip(pivotX,pivotY,angle,55);
        shootBullet(muzzle.x,muzzle.y,aim,11,0,mainTower.damage);
        mainTower.lastShot=now;
      }
    }else if(mouse.x>mainTower.x && mouse.y<groundY-2){
      let aim={x:mouse.x,y:mouse.y};
      let angle=Math.atan2(aim.y-pivotY,aim.x-pivotX);
      mainTower.angle=angle;
      let muzzle=getBarrelTip(pivotX,pivotY,angle,55);
      shootBullet(muzzle.x,muzzle.y,aim,11,0,mainTower.damage);
      mainTower.lastShot=now;
    }
  }

  // MINI TURRETS
  turrets.forEach(t=>{
    const turretPivotY=t.y-14;
    const pivotX=t.x-3;
    const pivotY=turretPivotY+5;

    let target=findBestTurretTarget(t);
    if(target){
      turretTargetCounts.set(target,(turretTargetCounts.get(target)||0)+(t.bullets||1));
      let aimPoint=getLeadAimPoint(pivotX,pivotY,target,t.bulletSpeed||10);
      t.angle=Math.atan2(aimPoint.y-pivotY,aimPoint.x-pivotX);
      if(now-t.lastShot>t.fireRate){
        let barrelLength=30 + t.level*6;
        let spreadStep=t.bullets>1 ? 0.04 : 0;

        if(t.level>=5){
          let level5PivotY=pivotY-4;
          let sideOffset=7;
          let leftBase={
            x:pivotX + Math.cos(t.angle + Math.PI/2)*sideOffset,
            y:level5PivotY + Math.sin(t.angle + Math.PI/2)*sideOffset
          };
          let rightBase={
            x:pivotX + Math.cos(t.angle - Math.PI/2)*sideOffset,
            y:level5PivotY + Math.sin(t.angle - Math.PI/2)*sideOffset
          };
          let leftMuzzle=getBarrelTip(leftBase.x,leftBase.y,t.angle,barrelLength);
          let rightMuzzle=getBarrelTip(rightBase.x,rightBase.y,t.angle,barrelLength);

          for(let i=0;i<t.bullets;i++){
            let angleOffset=(i-(t.bullets-1)/2)*spreadStep;
            let muzzle=(i%2===0)?leftMuzzle:rightMuzzle;
            shootBullet(muzzle.x,muzzle.y,aimPoint,t.bulletSpeed||10,angleOffset,t.damage||10);
          }
        }else{
          let muzzle=getBarrelTip(pivotX,pivotY,t.angle,barrelLength);
          for(let i=0;i<t.bullets;i++){
            let angleOffset=(i-(t.bullets-1)/2)*spreadStep;
            shootBullet(muzzle.x,muzzle.y,aimPoint,t.bulletSpeed||10,angleOffset,t.damage||10);
          }
        }

        t.lastShot=now;
      }
    }
  });

  // MISSILE LAUNCHER (avoid turret-focused planes, and spread across planes)
  missileTrucks.forEach(m=>{
    const pivotX=m.x;
    const pivotY=m.y-22;
    const tubeCount=Math.min(4, m.bullets||1);

    const ready = (now-m.lastShot>m.fireRate);

    const targets=selectMissileTargets(pivotX,pivotY,tubeCount,turretTargetCounts, ready ? missileReservedCounts : null);
    if(targets.length>0){
      // Aim the launcher at the primary target even if on cooldown
      const aim0=getLeadAimPoint(pivotX,pivotY,targets[0],5);
      m.angle=Math.atan2(aim0.y-pivotY, aim0.x-pivotX);

      if(ready){
        for(let i=0;i<targets.length;i++){
          const t=targets[i];
          const aimPoint=getLeadAimPoint(pivotX,pivotY,t,5);
          const angle=Math.atan2(aimPoint.y-pivotY, aimPoint.x-pivotX);
          const rowOff=(i-(tubeCount-1)/2)*9;
          const mx=pivotX + Math.cos(angle)*42 - Math.sin(angle)*rowOff;
          const my=pivotY + Math.sin(angle)*42 + Math.cos(angle)*rowOff;
          shootMissile(mx,my,aimPoint,m.damage||25,0);
        }
        m.lastShot=now;
      }
    }
  });

  bullets.forEach(b=>{
    b.x+=b.vx;
    b.y+=b.vy;
    if(b.y>groundY+6 || b.x>W || b.x<0 || b.y<0) b.dead=true;
  });

  missiles.forEach(m=>{
    m.x+=m.vx;
    m.y+=m.vy;
    if(m.x>W || m.y<0 || m.y>groundY+8) m.dead=true;
  });

  bullets.forEach(b=>{
    planes.forEach(p=>{
      if(!p.dead && Math.hypot(b.x-p.x,b.y-p.y)<15){
        p.hp-=b.damage||1;
        b.dead=true;
        if(p.hp<=0){p.dead=true; coins+=2; kills++;}
      }
    });
  });

  missiles.forEach(m=>{
    planes.forEach(p=>{
      if(!p.dead && Math.hypot(m.x-p.x,m.y-p.y)<25){
        p.hp-=m.damage||20;
        m.dead=true;
        if(p.hp<=0){p.dead=true; coins+=4; kills++;}
      }
    });
  });

  planes=planes.filter(p=>!p.dead);
  bullets=bullets.filter(b=>!b.dead);
  missiles=missiles.filter(m=>!m.dead);

  if(baseHP<=0){
    gameRunning=false;
    document.getElementById("deathScreen").style.display="flex";
  }

  document.getElementById("coins").innerText="Coins: "+coins;
  document.getElementById("cps").innerText="("+coinsPerSecond+" / sec)";
  document.getElementById("hp").innerText="Base HP: "+baseHP;
  document.getElementById("kills").innerText="Kills: "+kills;
  const minerBtn=document.getElementById("buyMinerBtn");
  if(minerBtn) minerBtn.innerText="Buy Miner ("+minerCost+")";
}

// ===== DRAW =====
function draw(){
  ctx.clearRect(0,0,W,H);

  // Ground
  ctx.fillStyle="#3b7a2a";
  ctx.fillRect(0,groundY,W,80);

  // Base area (gray)
  ctx.fillStyle="#555";
  ctx.fillRect(0,groundY-70,80,70);
  ctx.fillStyle="#444";
  ctx.fillRect(0,groundY-70,80,6);

  // Miners as gold piles (no text)
  const pileCount=Math.min(24,miners);
  for(let i=0;i<pileCount;i++){
    const col=i%8;
    const row=Math.floor(i/8);
    const px=8 + col*9;
    const py=groundY-12 - row*10;
    ctx.fillStyle="#d8a500";
    ctx.beginPath();
    ctx.arc(px,py,3.8,0,Math.PI*2);
    ctx.fill();
    ctx.fillStyle="#ffd447";
    ctx.beginPath();
    ctx.arc(px-1.2,py-1.3,1.5,0,Math.PI*2);
    ctx.fill();
  }

  // MAIN TOWER
  const towerPivotX=mainTower.x+5;
  const towerPivotY=mainTower.y-30;

  // Mounting plate
  ctx.fillStyle="#2d2d2d";
  ctx.fillRect(6, groundY-14, 68, 6);
  ctx.fillStyle="#1b1b1b";
  for(let i=0;i<5;i++){
    ctx.beginPath();
    ctx.arc(12+i*15, groundY-11, 1.6, 0, Math.PI*2);
    ctx.fill();
  }

  // Connector stem so the tower and base feel like one piece
  const stemTop=towerPivotY+22;
  const stemBottom=groundY-14;
  const stemH=stemBottom-stemTop;
  if(stemH>0){
    ctx.fillStyle="#7a7a7a";
    ctx.fillRect(towerPivotX-8, stemTop, 16, stemH);
    ctx.fillStyle="#5f5f5f";
    ctx.fillRect(towerPivotX+4, stemTop, 4, stemH);
  }

  // Tower body
  ctx.fillStyle="#9a9a9a";
  ctx.fillRect(towerPivotX-20, towerPivotY-14, 40, 36);
  ctx.fillStyle="#7f7f7f";
  ctx.fillRect(towerPivotX+14, towerPivotY-14, 6, 36);

  // Detail vents
  ctx.fillStyle="#6a6a6a";
  for(let i=0;i<5;i++){
    ctx.fillRect(towerPivotX+8, towerPivotY-6+i*5, 5, 2);
  }

  // Pivot ring
  ctx.fillStyle="#555";
  ctx.beginPath();
  ctx.arc(towerPivotX, towerPivotY+6, 10, 0, Math.PI*2);
  ctx.fill();
  ctx.fillStyle="#bdbdbd";
  ctx.beginPath();
  ctx.arc(towerPivotX, towerPivotY+6, 5.5, 0, Math.PI*2);
  ctx.fill();

  // Barrel (stops following cursor when auto is enabled)
  const ang=mainTower.auto ? mainTower.angle : Math.atan2(mouse.y-(towerPivotY+6),mouse.x-towerPivotX);
  ctx.save();
  ctx.translate(towerPivotX, towerPivotY+6);
  ctx.rotate(ang);

  ctx.fillStyle="#222";
  ctx.fillRect(0,-6,18,12);

  ctx.fillStyle="#111";
  ctx.fillRect(10,-4,45,8);
  ctx.fillStyle="#0a0a0a";
  ctx.fillRect(52,-5,7,10);

  if(mainTower.auto){
    // Short laser at the muzzle
    ctx.save();
    ctx.shadowColor="rgba(255,60,60,0.6)";
    ctx.shadowBlur=6;
    ctx.strokeStyle="rgba(255,60,60,0.95)";
    ctx.lineWidth=2.2;
    ctx.beginPath();
    ctx.moveTo(56,4);
    ctx.lineTo(74,4);
    ctx.stroke();
    ctx.restore();
  }

  ctx.restore();

  // TURRETS
  turrets.forEach(t=>{
    const turretPivotY=t.y-14;
    const pivotX=t.x-3;
    const pivotY=turretPivotY+5;

    const lvl=Math.max(1, Math.min(MAX_TURRET_LEVEL, t.level|0));
    const idx=lvl-1;

    const basePaint=["#2f2f2f","#26323d","#26352b","#3a3320","#3a261a"][idx];
    const baseShadow=["#1f1f1f","#1a242c","#1b241d","#272313","#271a12"][idx];
    const bodyPaint=["#9c9c9c","#8ea7c0","#8fbf9a","#c7b16a","#c89a74"][idx];
    const bodyShadow=["#7f7f7f","#6e8396","#6b946f","#9b884e","#9c6a45"][idx];
    const ringOuter=["#5e5e5e","#4f6a7a","#4c7a55","#7c6a2e","#7a4c2d"][idx];
    const ringInner=["#a9a9a9","#d0e0f0","#d4f0de","#f3e4a2","#ffd7b0"][idx];
    const barrelPaint=["#1b1b1b","#141c24","#132216","#2a210d","#2a140b"][idx];
    const barPaint=["#00e676","#2bd6ff","#00e676","#ffcc00","#ff7043"][idx];

    const baseW=34 + lvl*4;
    const baseH=8;
    const bodyW=20 + lvl*2;
    const bodyH=18 + lvl*1;
    const barrelLen=30 + lvl*6;

    // Base plate
    ctx.fillStyle=basePaint;
    ctx.fillRect(t.x-baseW/2, t.y-6, baseW, baseH);
    ctx.fillStyle=baseShadow;
    ctx.fillRect(t.x-baseW/2, t.y-2, baseW, 3);

    // Body
    ctx.fillStyle=bodyPaint;
    ctx.fillRect(t.x-bodyW/2, turretPivotY-2, bodyW, bodyH);
    ctx.fillStyle=bodyShadow;
    ctx.fillRect(t.x-bodyW/2, turretPivotY+bodyH-6, bodyW, 6);

    // Vents
    ctx.fillStyle="rgba(0,0,0,0.25)";
    for(let i=0;i<4;i++){
      ctx.fillRect(t.x+bodyW/2-5, turretPivotY+3+i*3, 3, 2);
    }

    // Pivot ring
    ctx.fillStyle=ringOuter;
    ctx.beginPath();
    ctx.arc(pivotX, pivotY, 7.5, 0, Math.PI*2);
    ctx.fill();
    ctx.fillStyle=ringInner;
    ctx.beginPath();
    ctx.arc(pivotX, pivotY, 4.4, 0, Math.PI*2);
    ctx.fill();

    // Barrel(s)
    ctx.save();
    ctx.translate(pivotX, pivotY);
    ctx.rotate(t.angle);

    ctx.fillStyle=barrelPaint;
    if(lvl>=5){
      ctx.fillRect(4,-9,barrelLen,4);
      ctx.fillRect(4,5,barrelLen,4);
      ctx.fillStyle="#0f0f0f";
      ctx.fillRect(4+barrelLen,-10,5,6);
      ctx.fillRect(4+barrelLen,4,5,6);
    }else{
      ctx.fillRect(4,-3,barrelLen,3);
      ctx.fillRect(4,1,barrelLen,3);
      ctx.fillStyle="#0f0f0f";
      ctx.fillRect(4+barrelLen,-4,4,5);
      ctx.fillRect(4+barrelLen,0,4,5);
    }
    ctx.restore();

    // Level bar + bracket label
    const barW=28, barH=4;
    const barX=t.x-barW/2;
    const barY=turretPivotY-16;
    const lvlPct=Math.max(0,Math.min(1,lvl/MAX_TURRET_LEVEL));
    ctx.fillStyle="rgba(0,0,0,0.45)";
    ctx.fillRect(barX,barY,barW,barH);
    ctx.fillStyle=barPaint;
    ctx.fillRect(barX,barY,barW*lvlPct,barH);

    ctx.fillStyle="white";
    ctx.font="10px Arial";
    ctx.textAlign="center";
    const levelTag=lvl>=MAX_TURRET_LEVEL ? "MAX" : ("L"+lvl);
    ctx.fillText("["+levelTag+" DMG "+(t.damage||1)+"]", t.x, barY-2);
  });

  // MISSILE LAUNCHER
  missileTrucks.forEach(m=>{
    const tubeCount=Math.min(4,m.bullets||1);
    const launchAngle=(typeof m.angle==='number') ? m.angle : -0.95;

    const lvl=Math.max(1, Math.min(5, m.level|0));
    const idx=lvl-1;
    const pedestalPaint=["#262626","#1f2a33","#1f2d24","#332b1b","#33211b"][idx];
    const pedestalTop=["#3b3b3b","#2d3e4d","#2e4632","#4b3f22","#4b2f22"][idx];
    const framePaint=["#515151","#4a667a","#4b7a58","#7f6a2e","#7a4c2d"][idx];
    const tubePaint=["#666","#6f8fa5","#73a383","#b8a254","#b3845e"][idx];
    const tubeInset=["#2f2f2f","#1f2b33","#1f2c22","#2d2412","#2a1a12"][idx];

    // Pedestal
    ctx.fillStyle=pedestalPaint;
    ctx.beginPath();
    ctx.ellipse(m.x,m.y-2,26,9,0,0,Math.PI*2);
    ctx.fill();
    ctx.fillStyle=pedestalTop;
    ctx.fillRect(m.x-10,m.y-22,20,20);

    // Launcher body + tubes
    ctx.save();
    ctx.translate(m.x,m.y-22);
    ctx.rotate(launchAngle);

    ctx.fillStyle=framePaint;
    ctx.fillRect(-4,-16,34,32);

    for(let i=0;i<tubeCount;i++){
      const rowOff=(i-(tubeCount-1)/2)*9;
      ctx.fillStyle=tubePaint;
      ctx.fillRect(0,rowOff-2,42,4);
      ctx.fillStyle=tubeInset;
      ctx.fillRect(10,rowOff-3,24,6);
      ctx.fillStyle="#5a5a5a";
      ctx.beginPath();
      ctx.moveTo(34,rowOff-4);
      ctx.lineTo(42,rowOff);
      ctx.lineTo(34,rowOff+4);
      ctx.closePath();
      ctx.fill();
      ctx.fillStyle="#b53333";
      ctx.fillRect(20,rowOff-3,4,6);
    }
    ctx.restore();

    // Bracket label
    ctx.fillStyle="white";
    ctx.font="10px Arial";
    ctx.textAlign="center";
    const tag=m.level>=5 ? "L5 MAX" : ("L"+m.level);
    const missileCountTag=(m.bullets||1)>1 ? (" x"+(m.bullets||1)) : "";
    ctx.fillText("["+tag+" DMG "+(m.damage||25)+missileCountTag+"]", m.x, m.y-44);
  });

  // PLANES
  planes.forEach(p=>{
    const x=p.x;
    const y=p.y;
    const base="#22384d";
    const accent=p.color||"#e6e6e6";

    // Fuselage
    ctx.fillStyle=base;
    ctx.fillRect(x-18, y-4, 30, 8);
    ctx.beginPath();
    ctx.arc(x-18, y, 4, 0, Math.PI*2);
    ctx.arc(x+12, y, 4, 0, Math.PI*2);
    ctx.fill();

    // Wings
    ctx.fillStyle="#2b4a66";
    ctx.fillRect(x-6, y-10, 20, 4);
    ctx.fillRect(x-2, y+6, 22, 4);

    // Tail
    ctx.fillStyle="#2b4a66";
    ctx.fillRect(x+10, y-8, 10, 2);
    ctx.fillRect(x+12, y-12, 4, 6);

    // Cockpit
    ctx.fillStyle="#b9c7d6";
    ctx.beginPath();
    ctx.ellipse(x-2, y-4, 4, 3, 0, 0, Math.PI*2);
    ctx.fill();

    // Accent stripe
    ctx.fillStyle=accent;
    ctx.fillRect(x-2, y-4, 3, 8);

    // Propeller
    ctx.save();
    ctx.translate(x-22, y);
    ctx.fillStyle="#222";
    ctx.beginPath();
    ctx.arc(0,0,2.2,0,Math.PI*2);
    ctx.fill();
    ctx.strokeStyle="#222";
    ctx.lineWidth=2;
    ctx.beginPath();
    ctx.moveTo(-6,0);
    ctx.lineTo(6,0);
    ctx.stroke();
    ctx.beginPath();
    ctx.moveTo(0,-6);
    ctx.lineTo(0,6);
    ctx.stroke();
    ctx.restore();
  });

  // BULLETS
  ctx.fillStyle="yellow";
  bullets.forEach(b=>{
    ctx.beginPath();
    ctx.arc(b.x,b.y,3,0,Math.PI*2);
    ctx.fill();
  });

  // MISSILES (match the launcher rockets)
  missiles.forEach(m=>{
    const a=Math.atan2(m.vy||0,m.vx||1);
    ctx.save();
    ctx.translate(m.x,m.y);
    ctx.rotate(a);

    ctx.fillStyle="#5a5a5a";
    ctx.fillRect(-10,-2,18,4);

    ctx.fillStyle="#2f2f2f";
    ctx.fillRect(-2,-3,8,6);

    ctx.fillStyle="#b53333";
    ctx.fillRect(2,-3,2,6);

    ctx.fillStyle="#8a8a8a";
    ctx.beginPath();
    ctx.moveTo(8,-4);
    ctx.lineTo(14,0);
    ctx.lineTo(8,4);
    ctx.closePath();
    ctx.fill();

    ctx.fillStyle="#3a3a3a";
    ctx.fillRect(-10,-4,4,2);
    ctx.fillRect(-10,2,4,2);

    ctx.fillStyle="orange";
    ctx.beginPath();
    ctx.arc(-11,0,2.5,0,Math.PI*2);
    ctx.fill();

    ctx.restore();
  });
}

// ===== LOOP =====
let last=0;
function loop(t){
  let dt=t-last; last=t;
  update(dt);
  draw();
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
</script>
</body>
</html>





















