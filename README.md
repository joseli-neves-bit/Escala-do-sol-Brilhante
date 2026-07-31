# Projeto: Sol e Nuvens 🌞☁️

Este projeto foi desenvolvido como parte dos desafios de programação da **Khan Academy**.  
O objetivo é desenhar um sol com raios e algumas nuvens no céu, utilizando funções e transformações gráficas (`translate`, `scale`, `pushMatrix`, `popMatrix`).  

O sol é desenhado com a função `drawSun()`, que cria tanto o círculo central quanto os raios solares.  
As nuvens são desenhadas com a função `drawCloud()`, posicionadas em diferentes locais da tela.  
O fator de escala (`scaleF`) é usado para aumentar ou diminuir o tamanho do sol, mantendo-o centralizado no centro da tela.

---

## 🧩 Código completo

```javascript
angleMode = "degrees";
var backgroundColor = color(135, 206, 250);
var sunColor = color(255, 255, 0);
var sunStrokeColor = color(200, 200, 0);
var sunDiameter = 100;

var drawCloud = function() {
    noStroke();
    fill(255, 255, 255);
    ellipse(0, 0, 126, 97);
    ellipse(60, 0, 70, 60);
    ellipse(-60, 0, 70, 60);
};

var drawSunRay = function() {
    fill(sunColor);
    noStroke();
    triangle(0, 90, -40, 0, 40, 0);
};

var drawSun = function() {
    // desenhar raios do sol
    for (var i = 0; i < 360; i += 15) {
        pushMatrix();
        translate(200,200);   // centro da tela
        rotate(i);
        drawSunRay();
        popMatrix();
    }
    
    // desenhar centro do sol
    fill(sunColor);
    stroke(sunStrokeColor);
    ellipse(200,200, sunDiameter, sunDiameter);
};

// fundo
background(backgroundColor);

// fator de escala
var scaleF = 1.5;

pushMatrix();
// corrigir deslocamento causado pela escala
translate(-200 * (scaleF - 1), -200 * (scaleF - 1));
// levar o sol para o centro da tela
translate(200, 200);
// aplicar escala
scale(scaleF);
// desenhar o sol
drawSun();
popMatrix();

// nuvem 1
pushMatrix();
translate(100, 100);
drawCloud();
popMatrix();

// nuvem 2
pushMatrix();
translate(300,150);
drawCloud();
popMatrix();
