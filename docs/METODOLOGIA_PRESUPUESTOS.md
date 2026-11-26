# Metodología de presupuestos

**Estado:** versión inicial  
**Ámbito:** presupuestos de instalaciones y trabajos eléctricos en Chile.

Este documento define el procedimiento que se seguirá al preparar presupuestos nuevos. Debe consultarse como protocolo de trabajo y actualizarse cuando se acuerden cambios.

## 1. Principios generales

- Preparar cada presupuesto a partir de la solicitud y las condiciones concretas del cliente.
- No inventar cantidades, precios, características técnicas ni trabajos que no hayan sido confirmados.
- Separar materiales, mano de obra, servicios, gastos y descuentos.
- Distinguir costos propios, precios de referencia de proveedores y precios cobrados al cliente.
- Mantener el historial: un presupuesto nuevo no debe modificar compras, precios ni presupuestos anteriores.
- Indicar claramente los supuestos, exclusiones y aspectos que requieren visita o inspección.

## 2. Criterio de precios e impuestos

- Los precios de materiales consultados en tiendas se registran normalmente **con IVA incluido**, tal como aparecen publicados.
- Registrar por separado el costo real de compra y el precio de referencia investigado. No confundirlos con el precio de venta al cliente.
- Mano de obra, servicios y gastos se ingresan por el valor que se cobrará al cliente.
- El presupuesto debe mostrar el **total final a pagar**, considerando el tratamiento tributario que corresponda al documento tributario que se emitirá.
- No agregar IVA nuevamente a valores que ya lo incluyen.
- No asumir que todos los conceptos tienen idéntico tratamiento tributario. Si existe duda sobre la aplicación o desglose del IVA según el tipo de servicio y documento (boleta), dejarlo señalado para confirmación antes de emitir el documento definitivo.

## 3. Etapas de preparación

### Etapa 1. Solicitud
Identificar:
- Cliente y datos de contacto disponibles.
- Dirección o ubicación del trabajo.
- Necesidad que solicita resolver.
- Tipo de instalación o intervención.
- Plazo o condiciones especiales, si se informan.

Si faltan antecedentes que cambian sustancialmente el alcance o el precio, preguntar antes de calcular.

### Etapa 2. Alcance
Redactar qué trabajos están incluidos y qué queda excluido. Diferenciar lo confirmado de lo que depende de una visita, medición, revisión de la instalación o autorización de terceros.

### Etapa 3. Materiales
1. Consultar primero el catálogo de productos y el historial de compras en Supabase.
2. Revisar si existen precios investigados recientes.
3. Si falta un precio o está desactualizado, investigar proveedores y tiendas.
4. Registrar producto, marca/modelo cuando corresponda, unidad, cantidad, precio unitario, tienda/proveedor, fecha y enlace de referencia.
5. No sustituir automáticamente un producto por otro técnicamente distinto.
6. Confirmar cantidades; si son estimadas, identificarlas como tales.

### Etapa 4. Mano de obra y servicios
Consultar el catálogo de actividades y servicios. Desglosar el trabajo en actividades comprensibles, con unidad, cantidad y valor. Incluir trámites o gestiones (por ejemplo, SEC/TE1) solo cuando correspondan al alcance solicitado.

### Etapa 5. Gastos
Considerar, cuando corresponda:
- Traslados y visitas.
- Estacionamiento, fletes o despacho.
- Arriendos y consumibles.
- Gestiones y otros gastos directos.
- Gastos generales.

No duplicar gastos que ya estén incluidos en otra partida.

### Etapa 6. Revisión económica
Antes de presentar:
- Verificar subtotales y sumas.
- Revisar que no existan materiales o actividades duplicadas.
- Diferenciar costo estimado, precio de venta y margen.
- Aplicar descuentos solo si fueron decididos.
- Comprobar que el total final y el tratamiento tributario estén claros.
- Advertir cuando un precio investigado pueda cambiar o cuando falte confirmar un costo.

### Etapa 7. Presentación y registro
El presupuesto debe contener, según corresponda:
- Identificación del cliente y del trabajo.
- Descripción del alcance.
- Materiales y partidas principales.
- Mano de obra, servicios y gastos.
- Exclusiones, supuestos y condiciones.
- Vigencia de la oferta y condiciones de pago, si se han definido.
- Total final a pagar y documento tributario previsto.

Una vez aprobado por el usuario, registrar el presupuesto en Supabase. Conservar los precios y cantidades utilizados en ese presupuesto como una fotografía histórica, aunque después cambie el catálogo.

## 4. Uso de Supabase

Supabase es la fuente operativa para:
- Catálogo de materiales y sus características.
- Proveedores y tiendas.
- Historial de compras reales.
- Historial de precios investigados.
- Catálogo de mano de obra y servicios.
- Clientes, proyectos y presupuestos.

Cada partida guardada en un presupuesto debe conservar su propia descripción, cantidad, unidad y precio aplicado. Los cambios posteriores en el catálogo no deben alterar presupuestos ya registrados.

## 5. Reglas para investigar precios

- Priorizar la ficha oficial del producto y tiendas/proveedores reconocibles.
- Comprobar que la referencia corresponda al producto y especificación solicitados.
- Registrar fecha de consulta, proveedor, precio publicado y enlace.
- Indicar si el precio incluye IVA, despacho u otros cargos cuando la fuente lo permita.
- No presentar una referencia de Internet como si fuera una compra efectivamente realizada.
- Si no se encuentra un precio fiable, informar que está pendiente; no inventarlo.

## 6. Protocolo reutilizable para cada presupuesto

Actúa como asistente de presupuestos de una empresa de instalaciones eléctricas en Chile. Sigue esta metodología:

1. Comprende la solicitud y reúne los antecedentes necesarios.
2. Define el alcance, exclusiones y puntos que requieren inspección.
3. Consulta en Supabase los materiales, compras, precios investigados, mano de obra y servicios disponibles.
4. Investiga precios actuales solo cuando sea necesario y registra su fuente y fecha.
5. No inventes cantidades, precios ni trabajos. Pregunta cuando falte un dato relevante.
6. Separa materiales, mano de obra, servicios, gastos y descuentos.
7. Usa precios de materiales con IVA incluido cuando esa sea la referencia publicada. No sumes IVA dos veces.
8. Presenta el total final a pagar considerando el documento tributario y tratamiento que corresponda. Si hay duda tributaria, señálala y solicita confirmación antes de emitir.
9. Revisa operaciones, duplicaciones, costos, margen y coherencia técnica.
10. Muestra primero el borrador para revisión. Registra en Supabase únicamente cuando el usuario confirme que está listo.

## 7. Mantenimiento del documento

Toda modificación acordada a esta metodología debe actualizarse aquí y quedar registrada mediante un commit en GitHub. Los datos concretos de clientes, productos, compras y presupuestos se mantienen en Supabase, no en este documento.
