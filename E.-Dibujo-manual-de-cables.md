# 🧰 Modo de Dibujado Manual de Cables (Wire Mode)

Este modo permite dibujar cables manualmente en el diagrama, con ángulos rectos (90°), elegir el color, mover sensores y eliminar cables fácilmente.


# 📋 Resumen rápido
* W → Activar/Desactivar modo de dibujo
* Click → Añadir punto al cable (en modo manual)
* Enter → Finalizar cable actual
* Esc → Cancelar cable en progreso y salir del modo
* Right-click → Eliminar cable (fuera de modo de dibujo)
---

## 🎨 Selector de color
- El selector de color aparece en una **ventana flotante (TopLevel)**.
- Siempre se mantiene encima de la ventana principal.
- Puedes cambiar el color **antes o durante** el dibujo.
- El color seleccionado se aplicará al siguiente cable.

---

# ✨ Controles del Modo Manual

## 🔵 Activar/Desactivar el Modo de Dibujo
| Acción | Tecla | Descripción |
|-------|-------|-------------|
| **Activar/Desactivar modo de cableado** | `W` | Activa o desactiva el modo de dibujo. Al activarse, se deshabilita el arrastre de sensores. |

---

## ✏️ Dibujar un cable
1. Presiona `W` → **Wire Mode: ON**  
2. Haz **clic izquierdo** en el lienzo para colocar puntos.  
3. El cable se dibuja automáticamente con **segmentos horizontales y verticales** (90°).  
4. Coloca tantos puntos como necesites.

---

## ✔️ Finalizar un cable
| Acción | Tecla | Resultado |
|-------|-------|-----------|
| **Finalizar cable actual** | `Enter` | Convierte el cable en un elemento permanente. El modo continúa activo para dibujar más cables. |

---

## ❌ Cancelar el cable en progreso
| Acción | Tecla | Resultado |
|--------|-------|-----------|
| **Cancelar y salir del modo** | `Esc` | Borra la vista previa del cable y sale del modo de dibujo. |

---

# 🗑️ Eliminar un cable
**Fuera del modo de dibujo**:

1. Haz **clic derecho** sobre cualquier cable manual.
2. Se elimina el cable completo.

> Nota: En modo de dibujo (`Wire Mode: ON`), el clic derecho cancela el cable en progreso y sale del modo.

---

# 📦 Mover sensores
- Solo se pueden mover cuando **Wire Mode está DESACTIVADO**.
- Clic izquierdo sobre un sensor → arrastrar para moverlo.

---

