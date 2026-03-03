# graficacion
**Unidad 2**
**2.2 Representación matricial de las transformaciones bidimencionales**
```python
import bpy
import mathutils

def mover_en_x(nombre_obj, distancia_x):
    obj = bpy.data.objects[nombre_obj]
    mat_traslacion = mathutils.Matrix.Translation((distancia_x, 0.0, 0.0))
    obj.matrix_world = obj.matrix_world @ mat_traslacion
    
def mover_en_y(nombre_obj, distancia_y):
    obj = bpy.data.objects[nombre_obj]
    mat_traslacion = mathutils.Matrix.Translation((0.0, distancia_y, 0.0))
    obj.matrix_world = obj.matrix_world @ mat_traslacion
    
def mover_en_z(nombre_obj, distancia_z):
    obj = bpy.data.objects[nombre_obj]
    mat_traslacion = mathutils.Matrix.Translation((0.0, 0.0, distancia_z))
    obj.matrix_world = obj.matrix_world @ mat_traslacion

#mover_en_x("MiDibujo", 5.0)
#mover_en_y("MiDibujo", 5.0)
mover_en_z("MiDibujo", 1.0)
```

**Mover un objeto**
```python
import bpy

class ModalMoveOperator(bpy.types.Operator):
    """Controlar objeto con flechas izquierda/derecha"""
    bl_idname = "object.modal_move_operator"
    bl_label = "Modal Move Operator"

    def modal(self, context, event):
        # 1. Referencia al objeto por nombre (Tema 2.2)
        obj = bpy.data.objects.get("MiDibujo")
        
        # 2. Detectar eventos de teclado (Flechas)
        if event.type == 'LEFT_ARROW' and event.value == 'PRESS':
            # Traslación en X negativo (Tema 2.1.1)
            obj.location.x -= 0.5
            
        elif event.type == 'RIGHT_ARROW' and event.value == 'PRESS':
            # Traslación en X positivo (Tema 2.1.1)
            obj.location.x += 0.5

        # 3. Permitir salida del modo controlador
        elif event.type in {'ESC'}:
            print("Control finalizado.")
            return {'FINISHED'}

        return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        context.window_manager.modal_handler_add(self)
        print("Control activo: Usa flechas IZQ/DER. Presiona ESC para salir.")
        return {'RUNNING_MODAL'}

# Registro del operador en Blender
bpy.utils.register_class(ModalMoveOperator)

# Ejecutar el operador automáticamente al correr el script
bpy.ops.object.modal_move_operator('INVOKE_DEFAULT')
```

**Mover y girar**
```python
import bpy
import math

class TankController(bpy.types.Operator):
    bl_idname = "object.tank_controller"
    bl_label = "Controlador de Tanque"

    def modal(self, context, event):
        obj = context.active_object
        
        # Seguridad: Si no hay objeto o no se presiona tecla, pasar
        if not obj or event.value != 'PRESS':
            return {'PASS_THROUGH'}

        # 1. CORRECCIÓN DE UBICACIÓN (Punto de Pivote)
        # Esto hace que el tanque gire sobre su centro y no "salte" de lugar
        bpy.ops.object.origin_set(type='ORIGIN_GEOMETRY', center='MEDIAN')

        # 2. TRANSFORMACIONES (Unidad 2.1)
        
        # --- ROTACIÓN (Flechas Arriba/Abajo) ---
        # Usamos el eje Z para que el giro sea plano sobre la vista
        if event.type == 'UP_ARROW':
            obj.rotation_euler.y += math.radians(90) # Giro 90° Izquierda
            
        elif event.type == 'DOWN_ARROW':
            obj.rotation_euler.y -= math.radians(90) # Giro 90° Derecha

        # --- TRASLACIÓN (Flechas Derecha/Izquierda) ---
        elif event.type == 'RIGHT_ARROW':
            obj.location.x += 1.0
            
        elif event.type == 'LEFT_ARROW':
            obj.location.x -= 1.0

        # Salir con ESC
        elif event.type == 'ESC':
            print("Control finalizado")
            return {'FINISHED'}

        return {'RUNNING_MODAL'}

    def invoke(self, context, event):
        context.window_manager.modal_handler_add(self)
        return {'RUNNING_MODAL'}

# Registro del operador
try:
    bpy.utils.unregister_class(TankController)
except:
    pass

bpy.utils.register_class(TankController)
bpy.ops.object.tank_controller('INVOKE_DEFAULT')
```
