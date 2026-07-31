# Escala-do-sol-Brilhante
Duas versões de mudanças de escala de Sol com Nuvens projeto Khan academy
1° 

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
    //draw sun rays
    for ( var i=0; i<360; i += 15) { 
        pushMatrix();
        translate(width/2, height/2);
        rotate(i);
        drawSunRay();
        popMatrix();
    }
    
    //draw center of sun
    fill(sunColor);
    stroke(sunStrokeColor);
    ellipse(width/2, height/2, sunDiameter, sunDiameter);
};

//draw background
background(backgroundColor);

//draw sun
drawSun();

//draw clouds
pushMatrix();
translate(100, 100);
drawCloud();
popMatrix();

// desenhar nuvem 2
pushMatrix();
translate(300,150);
drawCloud();
popMatrix();

2° # Sol e Nuvens 🌞☁️

Projeto feito no Khan Academy/ProcessingJS para desenhar um sol com raios e nuvens.

## Como funciona
- Usa `drawSun()` para desenhar o sol e seus raios.
- Usa `drawCloud()` para desenhar nuvens.
- Aplica `scaleF` para aumentar ou diminuir o sol mantendo-o centralizado.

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
    //draw sun rays
    for ( var i=0; i<360; i += 15) { 
        pushMatrix();
        translate(200,200);
        rotate(i);
        drawSunRay();
        popMatrix();
    }
    
    //draw center of sun
    fill(sunColor);
    stroke(sunStrokeColor);
    ellipse(0,0, sunDiameter, sunDiameter);
};

//draw background
background(backgroundColor);

// fator de escala (aumenta o sol em 50%)
var scaleF = 1.5;

pushMatrix();
// parte 1: corrigir o deslocamento causado pela escala
translate(-200*(scaleF-1), -200*(scaleF -1));
scale(scaleF);
drawSun();
popMatrix();

//draw clouds
pushMatrix();
translate(200, 200);
drawCloud();
popMatrix();

// desenhar nuvem 2
pushMatrix();
translate(300,150);
drawCloud();
popMatrix();

