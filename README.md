# notas-de-estudo-paravini



function exercicio2() {
    const horasT = Number(prompt("digite outro numero:"))

    alert(qtdeH * horasT)


}
const buttonexercico2 = document.getElementById("ex2")
buttonexercico2.addEventListener("click", () => { exercicio2() })


function ex3() {
    const pesos1 = Number(prompt("digite o peso da pessoa 1:"))
    const pesos2 = Number(prompt("digite o peso da pessoa 2:"))
    const pesos3 = Number(prompt("digite o peso da pessoa 3:"))
    const pesos4 = Number(prompt("digite o peso da pessoa 4:"))
    const pesos5 = Number(prompt("digite o peso da pessoa 5:"))

    const resutados = (pesos1 + pesos2 + pesos3 + pesos4 + pesos5) / 5



    alert(resutados)
    alert(resutados)
}
const buttonex3 = document.getElementById("ex3")
buttonex3.addEventListener("click", () => { ex3() })




function ex4() {
    const temperaturags = Number(prompt("digite graus celsisus"))

    const resultados = (9 * temperaturags + 160) / 5

    alert(resultados)
}
const buttonex4 = document.getElementById("ex4")
buttonex4.addEventListener("click", () => { ex4() })



function ex5() {
    const milhas = Number(prompt("digite numeros de milha "))

    const resultados = milhas * 1.60098

    alert(resultados)

}
const buttonex5 = document.getElementById("ex5")
buttonex5.addEventListener("click", () => { ex5() })

function ex6() {
    const segundos = Number(prompt("digite segundos"))
    // 3600

    const minutos = segundos / 60
    const horas = segundos / 3600


    alert(segundos + " " + minutos + " " + horas)
}
const buttonex7 = document.getElementById("ex7")
buttonex7.addEventListener("click", () => { ex7() })

function ex7() {
    const km = Number(prompt("digite distancia"))
    const metros = (km) * 1000
    const cm = (metros) * 100


    alert(km)
    alert(metros)
    alert(cm)
}

function ex8() {
    const numero = Number(prompt("digite  um numero interiro "))
    alert(numero * 0)
    alert(numero * 1)
    alert(numero * 2)
    alert(numero * 3)
    alert(numero * 4)
    alert(numero * 5)
    alert(numero * 6)
    alert(numero * 7)
    alert(numero * 8)
    alert(numero * 9)
    alert(numero * 10)
}

const buttonex8 = document.getElementById("ex8")
buttonex8.addEventListener("click", () => { ex8() })
