# Reglas de Programación - CABA Pro

## Introducción

Estas reglas definen las normas técnicas esenciales que debe seguir todo el equipo durante el desarrollo de CABA Pro. Son las **reglas de CÓMO programar**, no qué funcionalidades implementar.

---

## Reglas Generales

### Principios Obligatorios
- **DRY (Don't Repeat Yourself)**: Evitar la duplicación de código
- **ETC (Easier To Change)**: Estructurar el código para facilitar cambios futuros
- **Principios SOLID**: Aplicar responsabilidad única, abierto/cerrado, etc.
- **Separación de capas**: Cada capa debe cumplir únicamente su función específica

### Comentarios Obligatorios en Archivos
Todo archivo .java debe comenzar con:
```java
/**
 * Autor: [Nombre del desarrollador]
 * Fecha: [DD/MM/YYYY] 
 * Rol: [Desarrollador/Arquitecto]
 * Descripción: [Propósito del archivo]
 */
```

---

## Reglas para Controladores

### Reglas Obligatorias

1. **Nunca realizar operaciones de lógica de negocio en los controladores**
   - Los controladores SOLO manejan HTTP requests/responses
   - Toda lógica debe delegarse a servicios
   - Usar `@Autowired` para inyectar servicios

2. **Toda ruta debe estar asociada a su respectivo controlador**
   - Usar `@RequestMapping` a nivel de clase
   - Usar `@GetMapping`, `@PostMapping` para métodos específicos
   - Nombres de rutas deben ser descriptivos

3. **Manejo obligatorio de errores**
   - Usar `try-catch` para capturar excepciones de servicios
   - Mostrar mensajes de error usando `RedirectAttributes`
   - Redirigir después de operaciones POST exitosas

4. **Validaciones en controladores**
   - Usar `@Valid` para validar DTOs automáticamente
   - Manejar `BindingResult` para errores de validación
   - Retornar al formulario si hay errores de validación

5. **Seguridad en controladores**
   - Usar `@PreAuthorize` para validar permisos específicos
   - Verificar que el usuario solo accede a sus propios datos
   - Validar roles antes de permitir operaciones

### Ejemplos de lo CORRECTO vs INCORRECTO

```java
// ✅ CORRECTO
@Controller
@RequestMapping("/admin/arbitros")
public class ArbitroController {
    
    @Autowired
    private ArbitroService arbitroService;
    
    @PostMapping
    public String crear(@Valid @ModelAttribute ArbitroDto dto, 
                       BindingResult result, RedirectAttributes flash) {
        if (result.hasErrors()) {
            return "admin/arbitros/formulario";
        }
        
        try {
            arbitroService.crear(dto);
            flash.addFlashAttribute("success", "Árbitro creado exitosamente");
        } catch (BusinessException e) {
            flash.addFlashAttribute("error", e.getMessage());
        }
        
        return "redirect:/admin/arbitros";
    }
}

// ❌ INCORRECTO
@Controller
public class BadArbitroController {
    
    @Autowired
    private ArbitroRepository repository; // ❌ NO acceso directo a repositorio
    
    @PostMapping
    public String crear(ArbitroDto dto) {
        // ❌ NO validaciones
        // ❌ NO manejo de errores
        
        // ❌ LÓGICA DE NEGOCIO EN CONTROLADOR
        if (repository.existsByEmail(dto.getEmail())) {
            // lógica aquí está MAL
        }
        
        Arbitro arbitro = new Arbitro(); // ❌ NO lógica de mapeo aquí
        repository.save(arbitro);
        
        return "success"; // ❌ NO redirigir después de POST
    }
}
```

---

## Reglas para Servicios

### Reglas Obligatorias

1. **Aplicar inyección de dependencias**
   - Usar `@Autowired` o inyección por constructor
   - Evitar la creación manual de objetos con `new` para beans gestionados
   - Inyectar repositorios y otros servicios necesarios

2. **Transaccionalidad obligatoria**
   - Usar `@Transactional` en todos los servicios
   - `@Transactional(readOnly = true)` para métodos de consulta
   - `@Transactional` para métodos que modifican datos

3. **Validaciones de negocio**
   - Validar TODOS los parámetros de entrada
   - Lanzar excepciones específicas con mensajes descriptivos
   - Validar reglas de negocio ANTES de persistir datos

4. **Manejo de excepciones**
   - Crear excepciones específicas del dominio
   - Usar `BusinessException` para errores de lógica de negocio
   - Nunca hacer `catch` sin re-lanzar o manejar apropiadamente

5. **Responsabilidad única**
   - Cada servicio debe manejar UNA entidad principal
   - No mezclar lógica de diferentes dominios en el mismo servicio
   - Delegar a otros servicios cuando sea necesario

### Ejemplos de lo CORRECTO vs INCORRECTO

```java
// ✅ CORRECTO
@Service
@Transactional
public class ArbitroService {
    
    @Autowired
    private ArbitroRepository arbitroRepository;
    
    @Autowired
    private NotificacionService notificacionService;
    
    @Transactional(readOnly = true)
    public List<Arbitro> buscarTodos() {
        return arbitroRepository.findByActivoTrue();
    }
    
    public Arbitro crear(ArbitroDto dto) {
        // Validar parámetros
        if (dto == null) {
            throw new IllegalArgumentException("Los datos del árbitro no pueden ser nulos");
        }
        
        // Validar reglas de negocio
        if (arbitroRepository.existsByNumeroIdentificacion(dto.getNumeroId())) {
            throw new BusinessException("Ya existe un árbitro con ese número de identificación");
        }
        
        // Procesar
        Arbitro arbitro = mapearDtoAEntidad(dto);
        arbitro = arbitroRepository.save(arbitro);
        
        // Efectos secundarios
        notificacionService.enviarBienvenida(arbitro);
        
        return arbitro;
    }
}

// ❌ INCORRECTO
@Service
public class BadArbitroService { // ❌ Falta @Transactional
    
    @Autowired
    private ArbitroRepository repo;
    
    public List<Arbitro> getAll() { // ❌ Falta @Transactional(readOnly = true)
        return repo.findAll(); // ❌ No filtra activos
    }
    
    public void create(ArbitroDto dto) { // ❌ Sin validaciones
        Arbitro a = new Arbitro(); // ❌ Sin mapeo apropiado
        repo.save(a); // ❌ Sin validaciones de negocio
        
        // ❌ Mezcla responsabilidades - envío de email aquí
        sendEmail(a.getEmail(), "Welcome");
    }
}
```

---

## Reglas para Repositorios

### Reglas Obligatorias

1. **Solo métodos de acceso a datos**
   - Los repositorios NO deben contener lógica de negocio
   - Solo queries y operaciones de persistencia
   - Extender `JpaRepository<Entidad, Long>`

2. **Naming de métodos**
   - Usar convenciones de Spring Data: `findBy`, `existsBy`, `countBy`
   - Nombres descriptivos que indiquen qué buscan
   - Incluir filtros relevantes como `AndActivoTrue`

3. **Queries personalizadas**
   - Usar `@Query` solo cuando los métodos derivados no sean suficientes
   - Preferir JPQL sobre SQL nativo
   - Usar `@Param` para parámetros nombrados

### Ejemplos de lo CORRECTO vs INCORRECTO

```java
// ✅ CORRECTO
@Repository
public interface ArbitroRepository extends JpaRepository<Arbitro, Long> {
    
    // Búsquedas específicas
    List<Arbitro> findByEspecialidadAndActivoTrue(Especialidad especialidad);
    List<Arbitro> findByEscalafonAndActivoTrue(String escalafon);
    
    // Validaciones
    boolean existsByNumeroIdentificacion(String numeroId);
    boolean existsByEmailAndActivoTrue(String email);
    
    // Query personalizada cuando sea necesario
    @Query("SELECT a FROM Arbitro a WHERE a.activo = true AND a.fechaCreacion >= :fecha")
    List<Arbitro> findArbitrosActivosDesde(@Param("fecha") LocalDateTime fecha);
}

// ❌ INCORRECTO
@Repository
public interface BadArbitroRepository extends JpaRepository<Arbitro, Long> {
    
    // ❌ LÓGICA DE NEGOCIO en repositorio
    default boolean canWorkOnDate(Long arbitroId, LocalDateTime date) {
        // Esta lógica debería estar en el Service
        Arbitro arbitro = findById(arbitroId).orElse(null);
        return arbitro != null && arbitro.isActivo();
    }
    
    // ❌ Nombres no descriptivos
    List<Arbitro> findByStuff(String something);
    
    // ❌ SQL nativo innecesario
    @Query(value = "SELECT * FROM arbitros WHERE activo = 1", nativeQuery = true)
    List<Arbitro> getActiveOnes();
}
```

---

## Reglas para Vistas Thymeleaf

### Reglas Obligatorias

1. **Sin lógica de negocio en plantillas**
   - Las vistas solo presentan datos
   - No realizar cálculos o validaciones en Thymeleaf
   - Delegar toda lógica a controladores y servicios

2. **Estructura de archivos**
   - Usar layouts comunes para evitar duplicación
   - Fragmentos reutilizables para elementos comunes
   - Organizar por funcionalidad en carpetas

3. **Formularios estandarizados**
   - Usar `th:object` para binding de datos
   - Mostrar errores de validación claramente
   - Incluir tokens CSRF automáticamente

4. **Mensajes y navegación**
   - Mostrar mensajes flash de success/error
   - Navegación consistente entre páginas
   - Breadcrumbs cuando sea apropiado

### Ejemplos de lo CORRECTO vs INCORRECTO

```html
<!-- ✅ CORRECTO -->
<!DOCTYPE html>
<html lang="es" xmlns:th="http://www.thymeleaf.org">
<head>
    <title th:text="${titulo} + ' - CABA Pro'">CABA Pro</title>
</head>
<body>
    <!-- Mensajes flash -->
    <div th:if="${success}" class="alert alert-success" th:text="${success}"></div>
    <div th:if="${error}" class="alert alert-danger" th:text="${error}"></div>
    
    <!-- Formulario con binding y validaciones -->
    <form th:action="@{/admin/arbitros}" th:object="${arbitroDto}" method="post">
        <div class="form-group">
            <label for="nombre">Nombre:</label>
            <input type="text" th:field="*{nombre}" class="form-control" />
            <span th:if="${#fields.hasErrors('nombre')}" 
                  th:errors="*{nombre}" class="text-danger"></span>
        </div>
        
        <button type="submit" class="btn btn-primary">Crear</button>
    </form>
    
    <!-- Solo presentación de datos -->
    <table class="table">
        <tr th:each="arbitro : ${arbitros}">
            <td th:text="${arbitro.nombre}"></td>
            <td th:text="${arbitro.especialidad}"></td>
        </tr>
    </table>
</body>
</html>

<!-- ❌ INCORRECTO -->
<div>
    <!-- ❌ LÓGICA DE NEGOCIO en vista -->
    <span th:text="${arbitro.calcularEdad()}"></span>
    
    <!-- ❌ Sin binding apropiado -->
    <input type="text" name="nombre" />
    
    <!-- ❌ Sin mostrar errores de validación -->
    <form action="/arbitros" method="post">
        <!-- campos sin validación -->
    </form>
    
    <!-- ❌ Lógica compleja en template -->
    <div th:if="${arbitro.especialidad == 'CAMPO' and arbitro.escalafon == 'FIBA' and arbitro.activo}">
        <!-- Esta lógica debería estar en el controlador -->
    </div>
</div>
```

---

## Reglas de Configuración

### Spring Security

1. **Configuración de rutas obligatoria**
   - Proteger rutas administrativas: `/admin/**` solo para `ROLE_ADMIN`
   - Permitir recursos estáticos: `/css/**`, `/js/**`, `/images/**`
   - Página de login personalizada

2. **Validación de permisos**
   - Usar `@PreAuthorize` para validaciones específicas
   - Verificar propiedad de datos antes de permitir acceso
   - Manejar errores de acceso apropiadamente

### Base de Datos

1. **Configuración externalizada**
   - Usar `application.yml` para configuración
   - Variables de entorno para datos sensibles
   - Perfiles diferentes para desarrollo y producción

2. **Migraciones de esquema**
   - Usar Flyway o Liquibase para control de versiones
   - Scripts SQL versionados para cambios de esquema
   - Datos de prueba separados de estructura

---

## Reglas de Validación y Manejo de Errores

### Validaciones

1. **Validaciones en múltiples capas**
   - Frontend: JavaScript para UX
   - Backend: Bean Validation con anotaciones
   - Base de datos: Constraints para integridad

2. **Anotaciones de validación**
   - `@NotNull`, `@NotBlank` para campos obligatorios
   - `@Email`, `@Pattern` para formatos específicos
   - `@Valid` en controladores para activar validación

### Excepciones

1. **Excepciones específicas del dominio**
   - Crear excepciones que representen errores específicos
   - Mensajes descriptivos y útiles para el usuario
   - Jerarquía de excepciones clara

2. **Manejo global de excepciones**
   - `@ControllerAdvice` para manejo centralizado
   - Logging apropiado de errores
   - Respuestas consistentes para errores similares

---

## Reglas de Testing

### Tests Obligatorios

1. **Tests unitarios para servicios**
   - Mockear dependencias usando `@Mock`
   - Probar casos felices y casos de error
   - Cobertura mínima del 80% en lógica de negocio

2. **Tests de integración para controladores**
   - Usar `@WebMvcTest` para tests de controladores
   - Probar flujo completo de requests
   - Validar respuestas HTTP y redirecciones

### Naming de Tests

- Usar patrón: `deberia_[resultado]_cuando_[condicion]()`
- Ejemplo: `deberia_lanzarExcepcion_cuando_arbitroNoExiste()`
- Tests descriptivos que expliquen qué prueban

---

## Reglas de Logging y Debugging

### Logging

1. **Usar logger apropiado**
   ```java
   // ✅ CORRECTO
   @Service
   public class ArbitroService {
       private static final Logger logger = LoggerFactory.getLogger(ArbitroService.class);
       
       public Arbitro crear(ArbitroDto dto) {
           logger.info("Creando árbitro: {}", dto.getNombre());
           try {
               return arbitroRepository.save(arbitro);
           } catch (Exception e) {
               logger.error("Error creando árbitro", e);
               throw new BusinessException("Error interno");
           }
       }
   }
   
   // ❌ INCORRECTO
   System.out.println("Creando árbitro"); // ❌ NUNCA
   ```

2. **Qué loggear**
   ```java
   // ✅ CORRECTO - Información útil
   logger.info("Usuario {} intentó acceder a {}", username, requestPath);
   logger.warn("Arbitro {} tiene muchas asignaciones: {}", arbitroId, count);
   logger.error("Fallo conexión BD", exception);
   
   // ❌ INCORRECTO - Información inútil
   logger.info("Entrando al método");
   logger.debug("Variable x = " + x);
   ```

### Debugging

1. **No dejar código de debug**
   ```java
   // ❌ INCORRECTO - Limpiar antes de commit
   System.out.println("Debug: usuario = " + user);
   // TODO: arreglar esto mañana
   
   // ✅ CORRECTO - Solo si es necesario con ticket
   // TODO: TICKET-123 - Optimizar query de búsqueda
   ```

---

## Checklist de Verificación

### Antes de cada Commit

- [ ] Código sigue Google Java Style Guide
- [ ] Sin `System.out.println()` en el código
- [ ] Headers de archivos completos
- [ ] Excepciones manejadas apropiadamente
- [ ] Validaciones implementadas en capas correctas
- [ ] Tests unitarios para nueva funcionalidad
- [ ] Sin warnings de compilación

### Antes de Pull Request

- [ ] Separación de capas respetada (MVC)
- [ ] Servicios son transaccionales
- [ ] Controladores no contienen lógica de negocio
- [ ] Vistas no contienen lógica de negocio
- [ ] Seguridad implementada correctamente
- [ ] Documentación actualizada si es necesario

---

 El cumplimiento de estas reglas es **obligatorio** y será verificado en cada revisión de código.