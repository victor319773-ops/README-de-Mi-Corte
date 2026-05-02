# README-de-Mi-Corte
Este proyecto se rige bajo los lineamientos de la norma IEEE 12207, adaptada a los estándares de calidad de software vigentes . Se enfoca en el ciclo de vida de desarrollo ágil para soluciones en la nube, garantizando la trazabilidad desde el requerimiento hasta el despliegue en Render.com.

# Elaborado por: Victor Aaron Rubio Villar

###  **  FASE I planeacion de software **

1. Problemática
   Las gasolineras enfrentan descuadres diarios debido al registro manual de numeradores de
   bombas y la falta de control en los diversos métodos de pago (efectivo, vales, tarjetas). El error
   humano en el cálculo del "Corte de Caja" genera pérdidas financieras y retrasos operativos.
3. Objetivo general
   Desarrollar una aplicación web basada en Spring Boot que automatice el cálculo de ventas
   de combustible, concilie los ingresos por turno y proporcione un reporte de diferencias en
   tiempo real. 
5. Alcance (Modulos 3)
   Módulo de Ingresos: Registro de arqueo de caja desglosado por formas de pago (TPV,
   Efectivo, Créditos).
   Módulo de Inventario: Control de aceites y aditivos vendidos durante el despacho.
   Exclusiones: El sistema no realiza facturación electrónica ante el SAT ni control de nómina.
7. Programa de tiempo gantProject

    <img width="675" height="205" alt="scren1" src="https://github.com/user-attachments/assets/4a821388-442d-4a65-a8d1-f56c73a84b9a" />



###  **  FASE II analisis de software **


1. Requerimientos
   Funcional (RF): El sistema debe calcular automáticamente la diferencia entre el total
   esperado y el total entregado.
   No Funcional (RNF): La aplicación debe ser responsiva para su uso en tablets y
   dispositivos móviles de los despachadores.
   
3. Diagrama UML  de clases
   Se implementaron Diagramas de Clases para definir la relación entre las entidades (Corte,
   Bomba, Pago)
   
5. Diagrama UML de casos de uso
   Diagramas de Casos de Uso para definir el rol del Despachador (Ingreso de
   datos) y el Administrador (Revisión de reportes)


###  **  FASE III diseño de software **


1. Wireframes (Interfaces graficas tempranas)
   El diseño se basó en una arquitectura limpia y minimalista, priorizando botones grandes para
   el entorno de trabajo rudo de la gasolinera.

   
3. Diseño de base de datos (mínimo 3 tablas)
   
<img width="672" height="165" alt="tabla" src="https://github.com/user-attachments/assets/2b338d1c-6103-4b36-97e9-29723513305c" />

###  **  FASE IV desarrollo de software **

1. Conexión a base de datos
   Se utilizó Java 17 con el framework Spring Boot. La persistencia se manejó con Spring Data
   JPA conectando a una base de datos H2 para el entorno de producción en Render.
   
3. Programación de modulos web responsivos

   Para garantizar la operatividad en el entorno de la gasolinera, se desarrollaron interfaces adaptativas utilizando:

   Media Queries y Flexbox: Se implementó un diseño estandar que reorganiza los formularios de arqueo de caja de una disposición vertical    
   Touch-Friendly UI: Los inputs y botones de registro de numeradores tienen un tamaño mínimo de 48px, optimizando la interacción táctil     incluso en condiciones de uso rápido.

   Framework: Uso de Thymeleaf integrado con Bootstrap 5 para asegurar que el renderizado desde el servidor (Spring Boot) sea consistente    en cualquier navegador móvil.
   
5. Cierre conclusión FODA de proyecto y materia

   <img width="651" height="296" alt="foda" src="https://github.com/user-attachments/assets/fadcae7b-5cd2-4e39-beee-d2e74a3cd7c5" />


   
