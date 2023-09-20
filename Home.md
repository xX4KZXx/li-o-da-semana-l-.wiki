Código da lição dos dias da semana:

fun main (){ print("Digite o dia da semana"); var dia = readLine()?.toIntOrNull() ?:0; val result = when (dia) { 1 -> "Domingo" 2 -> "Segunda-feira" 3 -> "Terça-feira" 4 -> "Quarta-feira" 5 -> "Quinta-feira" 6 -> "Sexta-feira" 7 -> "Sábado" else -> "Esse dia não existe" } println("O dia da semana é: "+result)
