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


// outro tema 


<!DOCTYPE html>
<html long  = "pt-br"

 ><head>
 <meta charset="UTF-8" >
 <meta nome ="viewport" content="width=divice, initial-scale=1.0">
 <title >Document</title>
</head>

<body
></h1> AVALIACAO RENAN</h1>
<h2>QUESTAO:</h2>
<button id="questao1">QUETAO 1 </button>
<button id="questao2">QUETAO 2 </button>
<button id="questao3">QUETAO 3 </button>
<button id="questao4">QUETAO 4 </button>
 <script src="avalirean.js"></script>

</body>


</html>
// 

body {
    background-color: #EEE;
    margin: 0 auto;
    font-family: Arial, Helvetica, sans-serif;
}
h1 {
    margin: 0 0 20px 0;
}

header {
    background-color: #af6b4c;
    color: #FFF;
    text-align: center;
    padding: 16px;
}

header a {
    text-decoration: none;
    background-color: #6d4330;
    color: #FFF;
    border-radius: 4px;
    padding: 10PX 20PX;
    transition: background-color 1s ease;
}
header a:hover {
    background-color: #351f15;
}
/* Além do :hover existem também os estados :focus e :active que podem ser usados para melhorar a acessibilidade e a experiência do usuário */
main {
    padding: 16px; /*   %    rem  */
}

section {
    background-color: #FFF;
    padding: 16px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    border-radius: 8px;
    margin: 16px 0;
    /* margin-top: 16px;
    margin-bottom: 16px; */
}

.last {
    margin-bottom: 80px;
}
/* 
Você pode usar a classe .last para adicionar uma margem maior ao último elemento, 
ou usar o seletor :last-child para selecionar o último elemento de um tipo específico.
Exemplo:

section:last-child {
    margin-bottom: 80px;
} 
*/

h2 {
    border-bottom: 2px solid #af6b4c;
    padding-bottom: 8px;
    margin-bottom: 16px;
}

input, textarea, select {
    width: 99%;
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
}
#cor {
    width: 50px;
    height: 50px;
}

form div {
    margin-bottom: 16px;
}

form button {
    background-color: #af6b4c;
    color: #FFF;
    border-radius: 4px;
    border: none;
    padding: 12px 24px;
    cursor: pointer;
}
form button:hover {
    background-color: #48281a;
}

footer {
    background-color: #af6b4c;
    padding: 16px;
    text-align: center;
    color: #FFF;
    font-size: 16px;

    position: fixed;
    bottom: 0;
    width: 100%;
}

const numero1 = Number(prompt("digite um primeiro  numero"))
const numero2 = Number(prompt("digite um segundo   numero"))
function questao4() {
if (numero1 > numero2) {
    alert("maior" + numero1)

} else if (numero2 > numero1)
    alert("maior" + numero2)

else   { 
    alert("os numeros sao iguais ") 
 }
}
const buttonex4 = document.getElementById("questao4 ")
buttonex4.addEventListener("click", () => { questao4() })  

LET ocupado == 2

if (ocupado ==1 ) {
    cosole.log("ocipado") ;

} else if (ocupdo==2 ) {
    cosole.log("reservado");

} else {
    cosole.log("livre") ;
}

vinicius62085586@JLE106D060975 MINGW64 ~
$ cd Documents/

vinicius62085586@JLE106D060975 MINGW64 ~/Documents
$ git clone git@github.com:vinicin22/OutroRepo.git
Cloning into 'OutroRepo'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.

vinicius62085586@JLE106D060975 MINGW64 ~/Documents
$ cd OutroRepo

vinicius62085586@JLE106D060975 MINGW64 ~/Documents/OutroRepo (main)
$  code .

vinicius62085586@JLE106D060975 MINGW64 ~/Documents/OutroRepo (main)
$ ^C

vinicius62085586@JLE106D060975 MINGW64 ~/Documents/OutroRepo (main)

<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
   <button id="exercico">
    texto do botao - executar exs x
   </button>  
   <script src="scripts/exemplo.js"></script>
</body>
</html>