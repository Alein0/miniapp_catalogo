Nombre: David Alejandro Gonzalez Sierra	Código: 55823014
Angular Consulta Taller punto 6

1. Componentes básicos

Qué es un componente y su estructura (decorador @Component, selector, template, style).
Según Angular(2023), un componente es el que controla una parte de la pantalla que se le llama vista. Tiene una clase TypeScript que define la interacción entre el HTML y DOM, y un CSS la cual da la apariencia a la página. @Component es un decorador que indica que una clase es un componente de Angular y le da información sobre cómo debe funcionar y ser usada cuando se ejecute la aplicación. El selector le indica a angular que debe crear e insertar el componente donde se encuentre en la etiqueta HTML. El template Define el HTML que se usará para la vista del componente, ya sea directamente en el código o mediante una URL externa. El style define los estilos CSS específicos para un componente, ya sea escribiendo directamente en el código o proporcionando una URL a un archivo de estilos externo.

Diferencia entre un componente de página (vista completa) y uno reutilizable (ej. ProductCard).
Según Angular(2023), el componente de la página se debe crear varias veces, por lo que no es óptimo frente a uno reutilizable, donde no es necesario volver a crear uno nuevo simplificando el código.

2.Standalone Components (Angular 15+)
Qué significa que no hay módulos (NgModule).
Según Angular(2016), Significa que la aplicación no está organizada en módulos, lo que puede hacerla menos estructurada y difícil de mantener.

Uso de la propiedad standalone: true.
Según Angular(2023), permite que un componente funcione de forma independiente, sin necesidad de estar dentro de un NgModule.

Importación de otros componentes/módulos dentro de imports.
Según Angular(2023), se importan otros componentes o módulos que el componente necesita para funcionar. Esto permite reutilizar funcionalidades y estructuras de otras partes de la aplicación.

3.Data Binding
Interpolación ({{ }})
Según Angular(2023), en Angular se usa para insertar valores de variables o expresiones dentro del HTML, mostrando datos dinámicos en la vista

Property Binding ([prop]="value") 
Según Angular(2023), permite vincular el valor de una propiedad de un elemento del DOM a una expresión en el componente.

Event Binding ((event)="handler()")
Según Angular(2023), permite ejecutar una función del componente cuando ocurre un evento en el DOM, como un clic o una tecla presionada.

4. Directivas estructurales
*ngFor
Según Angular(2023), es una directiva en Angular que permite iterar sobre una lista de elementos y generar un bloque de HTML para cada uno.

*ngIf.
Según Angular(2023), es una directiva en Angular que permite mostrar u ocultar un elemento del DOM en función de una condición.

5. Decoradores @Input y @Output
@Input()
@Output()

Según Angular(2023), @Input() permite que un componente reciba datos del componente padre, mientras que @Output() permite que el componente hijo envíe eventos o datos al padre mediante un EventEmitter. Ambos son usados para la comunicación entre componentes en Angular.

Referencias

Angular. (2023). Angular.Io. https://v17.angular.io/guide/architecture-components


