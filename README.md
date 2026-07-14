Proyecto Integrador — Sistema de Calificaciones
ESTE ALGORITMO SE CREO PARA A MATERIA DE ALGORITMOS DE UKUEPA
Este módulo implementa un sistema modular para la gestión, análisis estadístico y ordenamiento de notas estudiantiles bajo el principio de responsabilidad única
// ==========================================
// SUBALGORITMOS SUBORDINADOS
// ==========================================

FUNCIÓN calcularPromedio(notas[], n) : REAL
    DEFINIR suma: REAL
    DEFINIR i: ENTERO
    suma <- 0
    PARA i DESDE 0 HASTA n-1 HACER
        suma <- suma + notas[i]
    FIN PARA
    RETORNAR suma / n
FIN FUNCIÓN

FUNCIÓN encontrarNotaAlta(notas[], n) : REAL
    DEFINIR max: REAL
    DEFINIR i: ENTERO
    max <- notas[0]
    PARA i DESDE 1 HASTA n-1 HACER
        SI notas[i] > max ENTONCES
            max <- notas[i]
        FIN SI
    FIN PARA
    RETORNAR max
FIN FUNCIÓN

FUNCIÓN encontrarNotaBaja(notas[], n) : REAL
    DEFINIR min: REAL
    DEFINIR i: ENTERO
    min <- notas[0]
    PARA i DESDE 1 HASTA n-1 HACER
        SI notas[i] < min ENTONCES
            min <- notas[i]
        FIN SI
    FIN PARA
    RETORNAR min
FIN FUNCIÓN

FUNCIÓN determinarAprobacion(promedio) : LOGICO
    SI promedio >= 60 ENTONCES
        RETORNAR VERDADERO
    SINO
        RETORNAR FALSO
    FIN SI
FIN FUNCIÓN

PROCEDIMIENTO ordenarNotas(notas[], n)
    DEFINIR i, j: ENTERO
    DEFINIR temp: REAL
    PARA i DESDE 0 HASTA n-2 HACER
        PARA j DESDE 0 HASTA n-2-i HACER
            SI notas[j] < notas[j+1] ENTONCES
                temp <- notas[j]
                notas[j] <- notas[j+1]
                notas[j+1] <- temp
            FIN SI
        FIN PARA
    FIN PARA
FIN PROCEDIMIENTO

PROCEDIMIENTO mostrarReporte(promedio, max, min, aprueba, notas[])
    IMPRIMIR "========== REPORTE FINAL DE CALIFICACIONES =========="
    IMPRIMIR "Promedio Final: ", promedio
    IMPRIMIR "Calificación Más Alta: ", max
    IMPRIMIR "Calificación Más Baja: ", min
    SI aprueba ENTONCES
        IMPRIMIR "Estado Final del Estudiante: APROBADO"
    SINO
        IMPRIMIR "Estado Final del Estudiante: REPROBADO"
    FIN SI
    IMPRIMIR "Notas Ordenadas (Mayor a Menor): "
    // Recorrido para imprimir el arreglo ya ordenado
FIN PROCEDIMIENTO

// ==========================================
// ALGORITMO PRINCIPAL COORDINADOR
// ==========================================
ALGORITMO GestionCalificaciones_Principal
    DEFINIR NOTAS: Arreglo de Reales
    DEFINIR N: ENTERO
    DEFINIR PROMEDIO_FINAL, NOTA_MAXIMA, NOTA_MINIMA: REAL
    DEFINIR ESTADO_APROBADO: LOGICO

    N <- ObtenerTamanoArreglo()
    NOTAS <- ObtenerNotasEstudiante()

    PROMEDIO_FINAL  <- calcularPromedio(NOTAS, N)
    NOTA_MAXIMA     <- encontrarNotaAlta(NOTAS, N)
    NOTA_MINIMA     <- encontrarNotaBaja(NOTAS, N)
    ESTADO_APROBADO <- determinarAprobacion(PROMEDIO_FINAL)
    
    LLAMAR ordenarNotas(NOTAS, N) 
    LLAMAR mostrarReporte(PROMEDIO_FINAL, NOTA_MAXIMA, NOTA_MINIMA, ESTADO_APROBADO, NOTAS)
FIN ALGORITMO
