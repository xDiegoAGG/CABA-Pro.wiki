# Guía de Estilo de Programación - CABA Pro

## Introducción

Esta guía define los estándares de codificación para el proyecto CABA Pro - Sistema de Gestión Integral de Arbitraje.

**El equipo CABA Pro ha adoptado oficialmente la [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) como nuestro estándar de programación.**

## ¿Por qué Google Java Style Guide?

- **Estándar de la industria**: Usado por Google, Netflix, Uber y proyectos enterprise
- **Documentación completa**: Especificaciones claras con ejemplos concretos
- **Herramientas automáticas**: Soporte completo con formatters automáticos
- **Consistencia probada**: Estándar maduro usado en producción
- **Compatibilidad**: Funciona con Visual Studio Code y otros IDEs

## Filosofía de Desarrollo

Siguiendo los principios de Google Java Style Guide:

- **Consistencia**: Todo el código debe verse como si lo hubiera escrito una sola persona
- **Legibilidad**: El código se lee más veces de las que se escribe
- **Mantenibilidad**: Facilitar cambios futuros y evolución del sistema

---

## Herramienta de Code Style Automático

### Implementación con Google Java Format

Para aplicar automáticamente la Google Java Style Guide, utilizamos **Google Java Format**, que es la implementación oficial de esta guía de estilos.

#### Configuración en pom.xml

```xml
<plugin>
    <groupId>com.diffplug.spotless</groupId>
    <artifactId>spotless-maven-plugin</artifactId>
    <version>2.43.0</version>
    <configuration>
        <java>
            <googleJavaFormat>
                <version>1.17.0</version>
                <style>GOOGLE</style>
            </googleJavaFormat>
            <removeUnusedImports />
            <trimTrailingWhitespace />
            <endWithNewline />
        </java>
    </configuration>
</plugin>
```

#### Comandos de uso diario

```bash
# Verificar si el código cumple Google Java Style Guide
mvn spotless:check

# Aplicar Google Java Style Guide automáticamente
mvn spotless:apply
```

#### Configuración en Visual Studio Code

1. **Instalar extensiones:**
   - Extension Pack for Java
   - Language Support for Java by Red Hat

2. **Configurar settings.json:**
   ```json
   {
     "[java]": {
       "editor.defaultFormatter": "redhat.java",
       "editor.formatOnSave": true
     },
     "java.format.settings.url": "https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml"
   }
   ```

3. **Resultado:**
   - El código sigue automáticamente Google Java Style Guide
   - Formateo al guardar archivos (Ctrl+S)
   - Consistencia total con `mvn spotless:apply`

---

## Aplicación de Google Java Style Guide

### Formato de Código

Seguimos exactamente las especificaciones de Google Java Style Guide:

**Indentación:**
- **2 espacios** (no 4, ni tabs) según Google Style
- **Continuación de líneas**: +4 espacios adicionales

**Longitud de líneas:**
- **Máximo 100 caracteres** según el estándar de Google
- **Romper líneas** en parámetros largos o cadenas de métodos

**Llaves:**
- **Estilo K&R**: Llaves de apertura en la misma línea
- **Sin líneas vacías** después de llaves de apertura
- **Siempre usar llaves** en if/else, incluso para una línea

**Ejemplo siguiendo Google Java Style:**
```java
public class ArbitroService {
  
  public List<Arbitro> buscarDisponibles(LocalDateTime fecha, Especialidad especialidad) {
    if (fecha == null || especialidad == null) {
      throw new IllegalArgumentException("Los parámetros no pueden ser nulos");
    }
    
    return arbitroRepository.findByEspecialidadAndActivoTrue(especialidad).stream()
        .filter(arbitro -> esDisponibleEnFecha(arbitro, fecha))
        .collect(Collectors.toList());
  }
  
  private boolean esDisponibleEnFecha(Arbitro arbitro, LocalDateTime fecha) {
    return !tieneConflictoHorario(arbitro, fecha);
  }
}
```

---

## Convenciones de Naming

### Nomenclatura según Google Java Style Guide

**Entidades del Dominio:**
- PascalCase descriptivo: `Arbitro`, `Partido`, `Torneo`, `Asignacion`
- Nombres en singular
- En español para reflejar el dominio del negocio

**Controladores:**
- Patrón: `[Entidad]Controller`
- Ejemplos: `ArbitroController`, `PartidoController`, `TorneoController`

**Servicios:**
- Patrón: `[Entidad]Service`
- Ejemplos: `ArbitroService`, `PartidoService`, `AsignacionService`

**Repositorios:**
- Patrón: `[Entidad]Repository`
- Ejemplos: `ArbitroRepository`, `PartidoRepository`

### Nomenclatura de Métodos

**Controladores:**
```java
@GetMapping
public String listar() { }          // Lista entidades

@GetMapping("/{id}")
public String mostrar() { }         // Muestra una entidad

@GetMapping("/nuevo")
public String mostrarFormulario() { } // Formulario creación

@PostMapping
public String crear() { }           // Procesa creación
```

**Servicios:**
```java
public Arbitro crearArbitro(ArbitroDto dto) { }
public List<Arbitro> buscarTodosActivos() { }
public List<Arbitro> buscarPorEspecialidad(Especialidad especialidad) { }
public void asignarArbitroAPartido(Long arbitroId, Long partidoId) { }
```

**Repositorios:**
```java
List<Arbitro> findByEspecialidadAndActivoTrue(Especialidad especialidad);
boolean existsByNumeroIdentificacion(String numeroId);
List<Partido> findByTorneoAndFechaBetween(Torneo torneo, LocalDateTime inicio, LocalDateTime fin);
```

### Variables y Constantes

**Variables camelCase:**
```java
private String nombreCompleto;
private String numeroIdentificacion;
private LocalDateTime fechaPartido;
private List<Asignacion> asignacionesPendientes;
```

**Constantes UPPER_SNAKE_CASE:**
```java
public static final String ROLE_ADMIN = "ROLE_ADMIN";
public static final String ROLE_ARBITRO = "ROLE_ARBITRO";
public static final int MAX_ARBITROS_POR_PARTIDO = 3;
```

**Enumeraciones PascalCase:**
```java
public enum Especialidad {
    CAMPO, MESA
}

public enum EstadoAsignacion {
    PENDIENTE, ACEPTADA, RECHAZADA
}
```

### Adaptación Específica para CABA Pro

**Nombres de dominio en español:**
- **Entidades**: `Arbitro`, `Partido`, `Torneo` (no en inglés)
- **Métodos descriptivos**: `asignarArbitroAPartido()` (nombres largos pero claros)
- **Variables del dominio**: `fechaPartido`, `numeroIdentificacion` (español para claridad del negocio)

**Justificación**: Nuestro dominio es específico del arbitraje en Colombia, y mantener los términos en español evita confusión entre los stakeholders y desarrolladores.

---

## Documentación de Código

### Headers Obligatorios

Cada archivo .java debe comenzar con:

```java
/**
 * Archivo: ArbitroController.java
 * Autor: [Nombre del desarrollador]
 * Fecha: [DD/MM/YYYY]
 * Rol en el equipo: [Desarrollador/Arquitecto]
 * Descripción: Controlador para la gestión administrativa de árbitros
 * Proyecto: CABA Pro - Sistema de Gestión Integral de Arbitraje
 */
```

### Comentarios Javadoc

Para métodos públicos importantes:

```java
/**
 * Busca árbitros disponibles para una fecha específica según especialidad.
 * 
 * @param fecha Fecha del partido
 * @param especialidad Especialidad requerida (CAMPO o MESA)
 * @return Lista de árbitros disponibles
 * @throws BusinessException si la fecha es inválida
 */
public List<Arbitro> buscarArbitrosDisponibles(LocalDateTime fecha, Especialidad especialidad) {
    // Implementación
}
```

---

## Organización de Archivos

### Estructura de Paquetes

```
com.cabapro
├── controller/              # Controladores web
│   ├── admin/              # Panel administrativo
│   │   ├── ArbitroController.java
│   │   ├── PartidoController.java
│   │   └── TorneoController.java
│   └── arbitro/            # Panel del árbitro
│       └── DashboardController.java
├── service/                # Lógica de negocio
│   ├── ArbitroService.java
│   ├── PartidoService.java
│   └── AsignacionService.java
├── repository/             # Acceso a datos
├── model/                  # Dominio
│   ├── entity/            # Entidades JPA
│   ├── dto/               # Data Transfer Objects
│   └── enums/             # Enumeraciones
└── config/                # Configuraciones Spring
```

### Orden en las Clases

1. **Anotaciones de clase**
2. **Constantes estáticas**
3. **Atributos de instancia**
4. **Constructores**
5. **Métodos públicos**
6. **Métodos privados**
7. **Getters y Setters**

---

## Estándares de Calidad y Mejores Prácticas

### Principios que Seguimos

**Código Autoexplicativo:**
- Los nombres deben decir exactamente qué hace el código
- Preferimos métodos pequeños con nombres largos y descriptivos
- Las variables deben explicar su propósito sin necesidad de comentarios

**Ejemplo de nuestro estándar:**
```java
// ✅ Código que elegimos escribir
public boolean puedeArbitrarEnFecha(Arbitro arbitro, LocalDateTime fechaPartido) {
    boolean noTieneConflicto = !tieneAsignacionEnRangoHorario(arbitro, fechaPartido);
    boolean especialidadCorrecta = arbitro.getEspecialidad().equals(partidoEspecialidad);
    boolean estaActivo = arbitro.isActivo();
    
    return noTieneConflicto && especialidadCorrecta && estaActivo;
}

// ❌ Código que evitamos
public boolean check(Arbitro a, LocalDateTime d) {
    return !hasConflict(a, d) && a.getSpec().equals(spec) && a.isActive();
}
```

### Manejo de Errores - Nuestro Estándar

**Excepciones descriptivas:**
```java
// ✅ Excepciones claras
if (arbitro == null) {
    throw new IllegalArgumentException("El árbitro no puede ser nulo para realizar la asignación");
}

if (partido.getFecha().isBefore(LocalDateTime.now())) {
    throw new BusinessException("No se pueden asignar árbitros a partidos que ya ocurrieron");
}

// ❌ Excepciones genéricas
if (arbitro == null) {
    throw new RuntimeException("Error");
}
```

### DRY (Don't Repeat Yourself)
- Extraer lógica común a métodos utilitarios
- Usar constantes para valores repetidos
- Templates Thymeleaf con fragmentos reutilizables

### SOLID
- **Single Responsibility**: Cada clase tiene una sola razón para cambiar
- **Dependency Injection**: Usar Spring Framework apropiadamente
- Controladores solo manejan HTTP
- Servicios solo contienen lógica de negocio
- Repositorios solo acceden a datos

### Manejo de Excepciones

```java
// Excepciones personalizadas del dominio
public class BusinessException extends RuntimeException { }
public class ArbitroNotFoundException extends BusinessException { }

// Uso en servicios
if (!arbitroRepository.existsById(id)) {
    throw new ArbitroNotFoundException("Árbitro no encontrado: " + id);
}
```

---

## Decisiones Específicas del Proyecto CABA Pro

### Por Qué Elegimos Este Estilo

**Nombres en español:**
- Nuestro cliente y usuarios finales hablan español
- Los documentos de requisitos están en español
- Evita traducciones innecesarias que pueden generar confusión
- Los árbitros y administradores entienden mejor el sistema

**Estructura de paquetes por funcionalidad:**
- Facilita encontrar código relacionado
- Separa claramente las responsabilidades
- Permite que cada desarrollador se especialice en una capa

**Validaciones estrictas:**
- El arbitraje requiere precisión absoluta
- Un error en asignaciones puede arruinar un torneo
- Preferimos fallar rápido con mensajes claros

### Estándares Específicos para CABA Pro

**Fechas y horarios:**
```java
// ✅ Siempre usar LocalDateTime para fechas de partidos
private LocalDateTime fechaPartido;

// ✅ Validar que las fechas sean futuras
if (fechaPartido.isBefore(LocalDateTime.now())) {
    throw new BusinessException("No se pueden programar partidos en el pasado");
}

// ✅ Formato consistente en vistas
// dd/MM/yyyy HH:mm para mostrar fechas al usuario
```

**Estados y enumeraciones:**
```java
// ✅ Estados claros del dominio
public enum EstadoAsignacion {
    PENDIENTE("Esperando respuesta del árbitro"),
    ACEPTADA("Confirmada por el árbitro"), 
    RECHAZADA("Rechazada por el árbitro");
    
    private final String descripcion;
    // Constructor y getter...
}
```

**Cálculos financieros:**
```java
// ✅ Siempre usar BigDecimal para dinero
public BigDecimal calcularPagoPartido(Arbitro arbitro, Partido partido) {
    BigDecimal tarifaBase = obtenerTarifaPorEscalafon(arbitro.getEscalafon());
    
    // Aplicar bonificaciones si aplica
    if (esPartidoNocturno(partido)) {
        BigDecimal bonificacion = tarifaBase.multiply(new BigDecimal("0.15"));
        tarifaBase = tarifaBase.add(bonificacion);
    }
    
    return tarifaBase.setScale(2, RoundingMode.HALF_UP);
}
```

---

## Verificación de Calidad

### Checklist Pre-Commit

Antes de cada commit:
- [ ] `mvn spotless:apply` ejecutado
- [ ] `mvn compile` sin errores
- [ ] Headers de archivos completos
- [ ] Sin `System.out.println()` en el código
- [ ] Nombres de variables descriptivos

### Mensajes de Commit

Seguir Conventional Commits:

```
feat: implementar CRUD completo de árbitros
fix: corregir validación de fechas en partidos
docs: actualizar README con instrucciones
style: aplicar formato Google Java Format
```

---

## Configuración de Desarrollo

### Variables de Entorno

```bash
DB_HOST=localhost
DB_PORT=3306
DB_NAME=caba_pro
DB_USERNAME=tu_usuario
DB_PASSWORD=tu_password
```

### Comandos Básicos

```bash
# Aplicar Google Java Style Guide
mvn spotless:apply

# Compilar
mvn clean compile

# Ejecutar aplicación
mvn spring-boot:run
```

---

## Conclusión

La adopción de Google Java Style Guide garantiza que todo el código del sistema CABA Pro mantenga los más altos estándares de calidad y profesionalismo. La automatización con Google Java Format nos permite enfocarnos en resolver problemas de negocio mientras mantenemos consistencia técnica.

El cumplimiento de esta guía es obligatorio y será verificado en cada revisión de código.