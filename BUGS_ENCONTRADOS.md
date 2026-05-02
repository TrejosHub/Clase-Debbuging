# Reporte de Bugs - Contador de Visitas

## Tabla Resumen de Bugs

| Bug | Síntoma | Causa | Solución |
|-----|---------|-------|----------|
| **Bug #1** | Al abrir la app, el contador siempre muestra el mismo número sin incrementar | Línea: `contadorGuardado = contadorGuardado + 0;` suma 0 en lugar de 1, por lo que nunca incrementa el contador | Cambiar `+ 0` a `+ 1`: `contadorGuardado = contadorGuardado + 1;` |
| **Bug #2** | Al cerrar la app completamente (swipe up) y volver a abrirla, el contador no persiste. Siempre muestra el mismo número | `dispose()` llama a `_guardarContador()` que es async, pero NO espera (await) a que termine. La app se cierra antes de que se complete el guardado en SharedPreferences | Usar `unawaited(_guardarContador());` en dispose(). `unawaited()` es la forma correcta en Flutter de indicar que intencionalmente no se espera a un Future, permitiendo que se complete en background antes de cerrar |
| **Bug #3** | Después de presionar "Reiniciar Contador", el contador muestra 0 correctamente, pero al cerrar y abrir la app, vuelve al número anterior en lugar de quedarse en 0 | En `_reiniciarContador()`, se llama `prefs.setInt('contador', 0);` sin await. Si el usuario cierra la app rápidamente, dispose() guarda antes de que se complete la operación async, y el setInt del reset nunca termina | Hacer await en el setInt: `await prefs.setInt('contador', 0);` para asegurar que se guarde completamente antes de retornar |

---

## Detalles de las Correcciones

### Cambios realizados en `lib/main.dart`:

#### 1. Agregar import para `unawaited`
```dart
import 'dart:async';  // Agregado para usar unawaited()
```

#### 2. Bug #1 - Incremento correcto
```dart
// ANTES (Incorrecto):
contadorGuardado = contadorGuardado + 0;

// DESPUÉS (Correcto):
contadorGuardado = contadorGuardado + 1;
```

#### 3. Bug #2 - Esperar guardado en dispose
```dart
// ANTES (Incorrecto):
@override
void dispose() {
  _guardarContador();  // No espera, app se cierra
  super.dispose();
}

// DESPUÉS (Correcto):
@override
void dispose() {
  unawaited(_guardarContador());  // Permite que se complete en background
  super.dispose();
}
```

#### 4. Bug #3 - Esperar guardado en reset
```dart
// ANTES (Incorrecto):
Future<void> _reiniciarContador() async {
  final prefs = await SharedPreferences.getInstance();
  prefs.setInt('contador', 0);  // No espera
  setState(() {
    _contador = 0;
  });
}

// DESPUÉS (Correcto):
Future<void> _reiniciarContador() async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setInt('contador', 0);  // Espera a completarse
  setState(() {
    _contador = 0;
  });
}
```

---

## Flujo de Ejecución Correcto

### Scenario 1: Incremento persistente
1. **Primer abre**: load(0) → +1 → muestra **1** → guarda 1
2. **Cierra y abre**: load(1) → +1 → muestra **2** → guarda 2
3. **Cierra y abre**: load(2) → +1 → muestra **3** → guarda 3

### Scenario 2: Reset y persistencia
1. Contador en **5**
2. Presiona "Reiniciar Contador" → espera `await prefs.setInt('contador', 0)` → muestra **0**
3. Cierra app → `dispose()` llama `unawaited(_guardarContador())` que guarda 0
4. **Abre app**: load(0) → +1 → muestra **1** ✓ (Comportamiento correcto)

---

## Conceptos Clave

- **`async/await`**: Necesario para esperar operaciones asincrónicas de SharedPreferences
- **`unawaited()`**: Indica intencionalmente que ignoramos un Future sin esperar, pero se completa en background
- **SharedPreferences**: Escritura inmediata en memoria, pero guardado en disco es async
- **`dispose()`**: Se llama al desmontar el widget. Debe garantizar que operaciones async se completen

