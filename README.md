# PC1 - Práctica Calificada 1
**Curso:** Diseño de Patrones de Software

---

### **Nombres y Apellidos:** ____________________________________________________
### **Código de Alumno:** _________________________
### **Fecha:** ___/___/______

---

## **PARTE II: CASO PRÁCTICO - IMPLEMENTACIÓN DE PRINCIPIOS SOLID (15 Puntos)**

### 📋 **INFORMACIÓN GENERAL**
- **Tiempo estimado:** 2-3 horas
- **Lenguaje:** Java
- **IDE Recomendado:** IntelliJ IDEA
- **Objetivo:** Implementar un sistema que respete los 5 principios SOLID.
- **Entrega:** El proyecto completo debe ser comprimido en un archivo `.zip` o `.rar` y subido al campus virtual en la semana correspondiente.

---

## 🎓 **INTRODUCCIÓN: ¿QUÉ SON LOS PRINCIPIOS SOLID?**

Los principios SOLID son 5 reglas fundamentales en el diseño orientado a objetos que nos ayudan a escribir código más limpio, mantenible y extensible.

- **S - Single Responsibility Principle (Responsabilidad Única):** Cada clase debe tener UNA sola razón para cambiar.
- **O - Open/Closed Principle (Abierto/Cerrado):** Las clases deben estar abiertas para extensión, pero cerradas para modificación.
- **L - Liskov Substitution Principle (Sustitución de Liskov):** Las clases hijas deben poder reemplazar a sus clases padres sin alterar el correcto funcionamiento del programa.
- **I - Interface Segregation Principle (Segregación de Interfaces):** Es mejor tener varias interfaces pequeñas y específicas que una sola interfaz grande y general.
- **D - Dependency Inversion Principle (Inversión de Dependencias):** Los módulos de alto nivel no deben depender de los de bajo nivel. Ambos deben depender de abstracciones.

---

## 🐾 **ENUNCIADO: SISTEMA DE GESTIÓN DE ZOOLÓGICO**

Se requiere desarrollar un sistema para gestionar los animales de un zoológico. Cada animal tiene diferentes habilidades y necesidades que deben ser modeladas de forma flexible y escalable.

### **ANIMALES A MODELAR:**

#### 🦁 **León**
- **Puede:** Caminar, Comer carne, Rugir.
- **No puede:** Volar, Nadar.

#### 🐧 **Pingüino**  
- **Puede:** Caminar, Nadar, Comer pescado (considerado carne para este caso).
- **No puede:** Volar.

#### 🦅 **Águila**
- **Puede:** Volar, Comer carne, Caminar.
- **No puede:** Nadar.

#### 🐠 **Pez**
- **Puede:** Nadar, Comer plantas.
- **No puede:** Caminar, Volar.

---

## 📝 **GUÍA DE IMPLEMENTACIÓN**

### **PASO 1: Crear las Interfaces (Principio de Segregación de Interfaces - ISP)**

Defina interfaces pequeñas y específicas para cada habilidad.

```java
// Interfaz para animales que pueden caminar
public interface Caminante {
    void caminar();
}

// Interfaz para animales que pueden volar
public interface Volador {
    void volar();
}

// Interfaz para animales que pueden nadar
public interface Nadador {
    void nadar();
}

// Interfaz para animales que comen carne
public interface Carnivoro {
    void comerCarne();
}

// Interfaz para animales que comen plantas
public interface Herbivoro {
    void comerPlantas();
}
```

### **PASO 2: Crear las Clases de Animales (SRP + LSP)**

Implemente una clase para cada animal, aplicando únicamente las interfaces que correspondan a sus habilidades.

```java
// Ejemplo: León
public class Leon implements Caminante, Carnivoro {
    private String nombre;  // SRP: La clase solo gestiona datos y comportamiento del león
    private int edad;
    
    public Leon(String nombre, int edad) {
        this.nombre = nombre;
        this.edad = edad;
    }
    
    @Override
    public void caminar() {
        System.out.println(nombre + " camina majestuosamente por la sabana.");
    }
    
    @Override  
    public void comerCarne() {
        System.out.println(nombre + " devora su presa.");
    }
    
    // Getters
    public String getNombre() { return nombre; }
    public int getEdad() { return edad; }
}
```

**TAREA:** Crear las clases para `Pinguino`, `Aguila` y `Pez`.

### **PASO 3: Crear el Controlador de Actividades (DIP)**

Cree una clase `ControladorZoologico` que dependa de abstracciones (interfaces) para gestionar las actividades.

```java
public class ControladorZoologico {
    
    // DIP: El método depende de la interfaz Volador, no de una clase concreta como Aguila.
    public void realizarShowAereo(Volador volador) {
        System.out.println("🎪 ¡Iniciando show aéreo!");
        volador.volar();
        System.out.println("✅ Show aéreo completado\n");
    }
    
    // TAREA: Completa la implementación de los siguientes métodos.
    public void realizarShowAcuatico(Nadador nadador) {
        // Tu código aquí
    }
    
    public void alimentarCarnivoros(Carnivoro carnivoro) {
        // Tu código aquí  
    }
    
    public void alimentarHerbivoros(Herbivoro herbivoro) {
        // Tu código aquí
    }
    
    public void organizarCaminata(Caminante caminante) {
        // Tu código aquí
    }
}
```

### **PASO 4: Crear la Clase Principal (Main)**

La clase `Main` debe instanciar los objetos y demostrar el funcionamiento del sistema.

```java
public class Main {
    public static void main(String[] args) {
        // 1. Crear instancias de los animales
        Leon simba = new Leon("Simba", 5);
        Pinguino pingu = new Pinguino("Pingu", 3);
        Aguila calva = new Aguila("Calva", 2);
        Pez nemo = new Pez("Nemo", 1);
        
        // 2. Crear el controlador
        ControladorZoologico controlador = new ControladorZoologico();
        
        // 3. Ejecutar actividades usando el controlador
        System.out.println("--- Actividades del Zoológico ---");
        controlador.organizarCaminata(simba);
        controlador.realizarShowAereo(calva);
        controlador.realizarShowAcuatico(pingu);
        controlador.alimentarCarnivoros(simba);
        controlador.alimentarHerbivoros(nemo);
        
        System.out.println("\n🎉 ¡Día exitoso en el zoológico!");
    }
}
```

---

## ✅ **LISTA DE VERIFICACIÓN FINAL**

- **[ ] S - Responsabilidad Única:** Cada clase animal solo se ocupa de sus datos y habilidades. El controlador solo organiza actividades.
- **[ ] O - Abierto/Cerrado:** Se pueden agregar nuevos animales (ej. `Serpiente`) sin modificar el `ControladorZoologico` o las clases existentes.
- **[ ] L - Sustitución de Liskov:** Cualquier objeto que sea un `Volador` (como `Aguila`) puede ser pasado al método `realizarShowAereo`.
- **[ ] I - Segregación de Interfaces:** Las interfaces son pequeñas y específicas. Ninguna clase implementa métodos que no necesita.
- **[ ] D - Inversión de Dependencias:** El `ControladorZoologico` depende de interfaces, no de clases concretas.

---

## 📁 **ESTRUCTURA DE ARCHIVOS ESPERADA**

```
src/main/java/org/example/
├── Main.java
├── ControladorZoologico.java
├── animales/
│   ├── Leon.java
│   ├── Pinguino.java  
│   ├── Aguila.java
│   └── Pez.java
└── interfaces/
    ├── Caminante.java
    ├── Volador.java
    ├── Nadador.java
    ├── Carnivoro.java
    └── Herbivoro.java
```

**¡Buena suerte!** 🍀
