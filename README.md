# Conversor de Monedas Digital en Java  

Un **conversor de monedas digital** desarrollado en **Java** que permite transformar valores entre diferentes divisas utilizando tasas de cambio en tiempo real o configuradas manualmente.  
Este proyecto es ideal como práctica de programación orientada a objetos y uso de APIs externas en Java.  

---

## 📌 Características principales  
- Conversión entre múltiples monedas (USD, ARS, BRL, COP, etc.).  
- Integración con API de tipo de cambio (ej: [Exchangerates API](https://exchangeratesapi.io/) o [Currency API](https://currencyapi.com/)).  
- Interfaz de consola o interfaz gráfica (Java Swing/JavaFX, según versión).  
- Validación de entradas del usuario.  
- Manejo de excepciones para errores de conexión o divisas no soportadas.  

---

## ⚙️ Instalación  

### 1. Clonar el repositorio  
```bash
git clone https://github.com/usuario/conversor-monedas-java.git
cd conversor-monedas-java
2. Requisitos previos
Tener instalado Java JDK 17 o superior.

Tener instalado Maven 3.8+ (si el proyecto usa Maven).

3. Compilar el proyecto
bash
Copiar
Editar
mvn clean install
4. Ejecutar el proyecto
bash
Copiar
Editar
java -jar target/conversor-monedas-1.0.jar
🚀 Uso
Inicia el programa desde la terminal.

Selecciona la moneda de origen (ejemplo: USD).

Selecciona la moneda de destino (ejemplo: EUR).

Ingresa el monto a convertir.

El sistema mostrará el valor equivalente según la tasa de cambio.

Ejemplo en consola:

yaml
Copiar
Editar
Ingrese la moneda de origen: USD
Ingrese la moneda de destino: EUR
Ingrese el monto: 100
Resultado: 100 USD = 92.50 EUR
💻 Requisitos del sistema
Java JDK: 17+

Maven: 3.8+ (opcional si no se compila manualmente)

Conexión a Internet: necesaria para obtener tasas de cambio en tiempo real.

Sistema operativo: Windows, macOS o Linux

📚 Tecnologías utilizadas
Lenguaje: Java 17

Dependencias:

HttpClient para consumo de API REST

JSON.simple o Gson para parseo de respuestas JSON

Opcional: JavaFX/Swing para interfaz gráfica

🤝 Contribución
Haz un fork del repositorio.

Crea una rama para tu funcionalidad:

bash
Copiar
Editar
git checkout -b feature/nueva-funcionalidad
Haz commit de tus cambios:

bash
Copiar
Editar
git commit -m "Agrega nueva funcionalidad al conversor"
Haz push a tu rama:

bash
Copiar
Editar
git push origin feature/nueva-funcionalidad
Abre un Pull Request.
