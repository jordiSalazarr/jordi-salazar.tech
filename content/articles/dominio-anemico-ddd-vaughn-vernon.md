---
title: "El Dominio Anémico: el antipatrón silencioso que Vaughn Vernon nos advierte evitar"
slug: "dominio-anemico-ddd-vaughn-vernon"
date: 2026-03-09
draft: false
description: "Por qué un modelo de dominio sin comportamiento traiciona la esencia de DDD, y cómo construir entidades ricas siguiendo los principios de Implementing Domain-Driven Design."
tags: ["DDD", "Domain-Driven Design", "Software Architecture", "Vaughn Vernon"]
images: ["/articles/dominio-anemico-ddd-vaughn-vernon.png"]
lang: "es"
---
En demasiados proyectos enterprise, las clases de dominio son poco más que estructuras de datos con getters y setters. Toda la lógica de negocio vive en "servicios" que manipulan esas estructuras desde fuera. Vaughn Vernon, en su libro **Implementing Domain-Driven Design** (2013), dedica un esfuerzo considerable a explicar por qué esto es un antipatrón — y cómo construir la alternativa correcta.

## Qué es el Modelo de Dominio Anémico

El término fue acuñado originalmente por Martin Fowler, pero Vernon lo retoma con fuerza en el contexto de DDD. Un **modelo de dominio anémico** es aquel donde:

- Las entidades contienen únicamente **estado** (atributos y sus accessors).
- Todo el **comportamiento** (reglas de negocio, validaciones, transiciones de estado) reside en servicios de aplicación o, peor aún, en controladores.
- El modelo "parece" orientado a objetos, pero en realidad es **programación procedural disfrazada**.

```java
// Modelo Anémico — la entidad es un saco de datos
public class Order {
    private String id;
    private String status;
    private BigDecimal total;
    private List<OrderLine> lines;

    // Solo getters y setters...
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
    public void setTotal(BigDecimal total) { this.total = total; }
}
```

```java
// El servicio hace TODO el trabajo
public class OrderService {
    public void confirmOrder(Order order) {
        if (!order.getStatus().equals("PENDING")) {
            throw new IllegalStateException("No se puede confirmar");
        }
        BigDecimal total = BigDecimal.ZERO;
        for (OrderLine line : order.getLines()) {
            total = total.add(line.getPrice().multiply(
                BigDecimal.valueOf(line.getQuantity())));
        }
        order.setTotal(total);
        order.setStatus("CONFIRMED");
    }
}
```

El problema parece sutil, pero es profundo: **el modelo no protege sus propias invariantes**. Cualquier código con acceso al setter puede poner la entidad en un estado inválido.

## Por qué Vernon lo considera un antipatrón

Vernon argumenta que el dominio anémico **viola el principio fundamental de DDD**: que el modelo de dominio debe ser la representación más fiel posible del conocimiento del negocio. Si las reglas viven dispersas en servicios, se pierde:

1. **Ubiquitous Language** — El código ya no habla el idioma del dominio. `order.confirm()` es mucho más expresivo que `orderService.confirmOrder(order)`. Cuando un experto de negocio dice "el pedido se confirma", está describiendo una acción **del pedido**, no de un servicio externo.

2. **Encapsulación de invariantes** — Las reglas de negocio quedan expuestas y duplicadas. Si dos servicios distintos necesitan confirmar un pedido, ambos reimplementan (o copian) la validación. Es cuestión de tiempo antes de que diverjan.

3. **Expresividad del modelo** — Un modelo rico comunica intención. Un modelo anémico requiere que leas el servicio para entender qué puede hacer una entidad.

> "Si los objetos del dominio no tienen comportamiento, entonces no tienes un modelo de dominio — tienes un modelo de datos."
> — Vaughn Vernon, *Implementing Domain-Driven Design*

## La alternativa: un modelo de dominio rico

Vernon propone que las entidades y los agregados deben **encapsular su propio comportamiento**. La entidad es la guardiana de sus invariantes:

```java
// Modelo Rico — la entidad protege sus invariantes
public class Order {
    private OrderId id;
    private OrderStatus status;
    private Money total;
    private List<OrderLine> lines;

    public Order(OrderId id, List<OrderLine> lines) {
        if (lines == null || lines.isEmpty()) {
            throw new IllegalArgumentException(
                "Un pedido debe tener al menos una línea");
        }
        this.id = id;
        this.lines = List.copyOf(lines);
        this.status = OrderStatus.PENDING;
        this.total = calculateTotal();
    }

    public void confirm() {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException(
                "Solo un pedido pendiente puede confirmarse");
        }
        this.status = OrderStatus.CONFIRMED;
    }

    public void cancel(String reason) {
        if (this.status == OrderStatus.SHIPPED) {
            throw new IllegalStateException(
                "No se puede cancelar un pedido ya enviado");
        }
        this.status = OrderStatus.CANCELLED;
    }

    private Money calculateTotal() {
        return lines.stream()
            .map(OrderLine::subtotal)
            .reduce(Money.ZERO, Money::add);
    }

    // No hay setStatus(), no hay setTotal()
}
```

Las diferencias clave:

- **No hay setters públicos** para estado crítico. El estado solo cambia a través de métodos con nombre de dominio (`confirm()`, `cancel()`).
- **Las invariantes se validan en el constructor** — es imposible crear un pedido sin líneas.
- **El total se calcula internamente** — ningún código externo puede establecer un total incorrecto.
- **Los métodos usan el lenguaje ubicuo** — `order.confirm()` es exactamente lo que diría un experto de negocio.

## El rol del servicio de aplicación

Vernon no dice que los servicios desaparezcan. Los **servicios de aplicación** siguen existiendo, pero su responsabilidad cambia radicalmente:

```java
public class OrderApplicationService {
    private final OrderRepository repository;
    private final EventPublisher events;

    public void confirmOrder(ConfirmOrderCommand cmd) {
        Order order = repository.findById(cmd.orderId());

        order.confirm();  // La lógica vive en el dominio

        repository.save(order);
        events.publish(new OrderConfirmed(order.id()));
    }
}
```

El servicio de aplicación **orquesta**, no decide. Su trabajo es:

- Cargar el agregado del repositorio.
- Invocar el método de dominio.
- Persistir los cambios.
- Publicar eventos si es necesario.

Toda la lógica de negocio está en `order.confirm()`, no en el servicio.

## Señales de que tu modelo es anémico

Vernon describe varios síntomas que delatan un modelo anémico en un proyecto real:

- **Servicios con cientos de líneas** que manipulan entidades campo por campo.
- **Entidades que son esencialmente DTOs** — tienen getters y setters, pero ningún método con significado de negocio.
- **Reglas de negocio duplicadas** en múltiples servicios que operan sobre la misma entidad.
- **Tests unitarios que solo prueban servicios**, nunca entidades — porque las entidades no tienen nada que probar.
- **Cambios de negocio que requieren modificar múltiples servicios** en lugar de un solo agregado.

## Por qué caemos en el modelo anémico

Es tentador preguntarse: si es un antipatrón tan claro, ¿por qué es tan común? Hay varias razones prácticas:

1. **Frameworks que lo fomentan** — muchos frameworks ORM requieren constructores vacíos y setters públicos para la hidratación. Esto empuja al desarrollador a exponer todo el estado.

2. **Separación mal entendida** — "separar la lógica en servicios" suena a buena arquitectura, pero confunde la separación de responsabilidades con la extracción de comportamiento del lugar donde pertenece.

3. **Inercia del modelo de datos** — equipos que diseñan primero la base de datos tienden a crear entidades que reflejan tablas, no conceptos de dominio.

4. **Comodidad a corto plazo** — un setter es más rápido de escribir que pensar en el método de dominio correcto. La deuda se paga después.

## Cómo migrar: el enfoque pragmático

Si ya tienes un modelo anémico en producción, Vernon sugiere un enfoque incremental:

1. **Identifica el agregado más crítico** — aquel donde las reglas de negocio son más complejas y el riesgo de inconsistencia es mayor.

2. **Mueve un comportamiento a la vez** — toma un método del servicio y conviértelo en un método de la entidad. Empieza por las validaciones y transiciones de estado.

3. **Elimina los setters** — reemplázalos por métodos con intención. `setStatus("CONFIRMED")` se convierte en `confirm()`.

4. **Protege el constructor** — asegura que no se pueda crear una instancia en estado inválido.

5. **Ajusta los tests** — los tests unitarios ahora deberían cubrir la entidad directamente. Si `order.confirm()` lanza una excepción cuando el estado no es PENDING, eso es un test del dominio.

> No necesitas reescribir todo el sistema de golpe. Cada setter que eliminas y cada método de dominio que creas es un paso hacia un modelo más expresivo y robusto.

## Conexión con otros conceptos de DDD

El modelo rico no existe en aislamiento. Vernon lo conecta con otros building blocks de DDD:

- **Value Objects** — tipos inmutables como `Money`, `OrderId` o `EmailAddress` que reemplazan primitivos y encapsulan validación. En el ejemplo anterior, `Money` sabe sumar importes y `OrderId` garantiza un formato válido.

- **Aggregates** — `Order` con sus `OrderLine` forman un agregado. El agregado raíz (`Order`) es el único punto de entrada para modificar el conjunto. Nadie accede directamente a una `OrderLine` para cambiar su precio.

- **Domain Events** — cuando `order.confirm()` se ejecuta, puede registrar un evento `OrderConfirmed` que otros bounded contexts consumirán. El evento nace en el dominio, no en el servicio.

## Conclusión

El modelo de dominio anémico es cómodo al principio y costoso a largo plazo. Vernon nos recuerda que **DDD no es solo patrones tácticos o estratégicos — es una forma de pensar el software donde el modelo de dominio es el corazón del sistema**, no un mero contenedor de datos.

Si tus entidades solo tienen getters y setters, no estás haciendo DDD. Estás haciendo programación procedural con objetos.

La próxima vez que vayas a escribir `entity.setStatus(newStatus)`, pregúntate: ¿qué operación de negocio representa este cambio? Y dale a esa operación un nombre que un experto de dominio reconozca.
