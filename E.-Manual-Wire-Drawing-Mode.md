# 🧰 Manual Wire Drawing Mode (Wire Mode)

This mode allows you to manually draw wires on the diagram with 90° angles, choose wire colors, move sensors, and delete wires easily.


# 📋 Quick Summary

* W → Toggle wire drawing mode
* Left-click → Add a point (wire mode only)
* Enter → Finalize current wire
* Esc → Cancel current wire & exit wire mode
* Right-click → Delete a wire (when wire mode is OFF)

---

## 🎨 Color Picker
- The color picker appears in a **floating TopLevel window**.
- It always stays on top of the main interface.
- You can change the wire color **before or during** drawing.
- The selected color applies to the next wire you draw.

---

# ✨ Wire Mode Controls

## 🔵 Activate/Deactivate Wire Mode
| Action | Key | Description |
|--------|-----|-------------|
| **Toggle wire drawing mode** | `W` | Activates or deactivates wire mode. When active, sensor dragging is disabled. |

---

## ✏️ Draw a Wire
1. Press `W` → **Wire Mode: ON**  
2. Left-click on the canvas to place points.  
3. The cable will automatically draw with **90° (horizontal → vertical)** routing.  
4. Add as many points as you need.

---

## ✔️ Finalize a Wire
| Action | Key | Result |
|--------|-----|--------|
| **Finalize the current wire** | `Enter` | Converts the preview into a permanent wire. Wire mode remains active so you can draw more. |

---

## ❌ Cancel the Wire in Progress
| Action | Key | Result |
|--------|-----|--------|
| **Cancel and exit wire mode** | `Esc` | Clears the preview and exits wire drawing mode. |

---

# 🗑️ Delete a Wire
**When NOT in wire mode**:

1. Right-click on any manually drawn wire.  
2. The entire wire will be deleted.

> Note: When in `Wire Mode: ON`, a right-click cancels the in-progress wire and exits wire mode.

---

# 📦 Move Sensors
- Sensors can only be moved when **Wire Mode is OFF**.
- Left-click and drag a sensor to reposition it.

---
