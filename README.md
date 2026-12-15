# AlmacenApp
una app de control de almacenes, facil de usar y entender
package com.empresa.almacen


import android.content.Context
import android.graphics.BitmapFactory
import android.net.Uri
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.compose.rememberLauncherForActivityResult
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.ImageBitmap
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

data class Producto(
    val nombre: String,
    val categoria: String,
    val cantidad: Int,
    val fechaEntrada: String,
    val precio: Double
)

data class Movimiento(
    val hora: String,
    val fecha: String,
    val categoria: String,
    val articulo: String,
    val cantidad: Int,
    val tipo: String = "Entrada"
)

data class Usuario(
    val nombre: String,
    val numero: String,
    val empresa: String,
    val cumpleanos: String
)

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            MaterialTheme {
                AlmacenApp()
            }
        }
    }
}

@Composable
fun AlmacenApp() {
    val context = LocalContext.current
    val preferencias = remember {
        context.getSharedPreferences("AlmacenAppPrefs", Context.MODE_PRIVATE)
    }

    val categorias = listOf(
        "Ropa", "Muebles", "Consolas", "Zapatos", "Cosméticos",
        "Autos", "Motos", "Maletas", "Arte", "Figuras"
    )

    var pantalla by remember { mutableStateOf("inicio") }
    var categoriaSeleccionada by remember { mutableStateOf("") }

    val productos = remember { mutableStateListOf<Producto>() }
    val movimientos = remember { mutableStateListOf<Movimiento>() }

    var usuarioGuardado by remember { mutableStateOf<Usuario?>(null) }

    // Preferencias del fondo personalizado
    var fondoUri by remember {
        mutableStateOf(preferencias.getString("fondo_uri", null))
    }

    var opacidad by remember {
        mutableFloatStateOf(preferencias.getFloat("fondo_opacidad", 0.35f))
    }

    // Selector de fotografías del dispositivo
    val selectorImagen = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.OpenDocument()
    ) { uri: Uri? ->
        if (uri != null) {
            try {
                context.contentResolver.takePersistableUriPermission(
                    uri,
                    android.content.Intent.FLAG_GRANT_READ_URI_PERMISSION
                )
                fondoUri = uri.toString()
            } catch (_: Exception) {
                fondoUri = uri.toString()
            }
        }
    }

    // Cargar la fotografía seleccionada
    val imagenFondo: ImageBitmap? = remember(fondoUri) {
        if (fondoUri == null) {
            null
        } else {
            try {
                context.contentResolver.openInputStream(Uri.parse(fondoUri!!))
                    ?.use { input ->
                        BitmapFactory.decodeStream(input)?.asImageBitmap()
                    }
            } catch (_: Exception) {
                null
            }
        }
    }

    Box(modifier = Modifier.fillMaxSize()) {

        // Fondo común para todas las pantallas
        if (imagenFondo != null) {
            Image(
                bitmap = imagenFondo,
                contentDescription = "Fondo personalizado",
                modifier = Modifier.fillMaxSize(),
                contentScale = ContentScale.Crop,
                alpha = opacidad
            )
        } else {
            Box(
                modifier = Modifier
                    .fillMaxSize()
                    .background(Color(0xFFF2F2F2))
            )
        }

        // Capa suave para mantener la legibilidad
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(Color.Black.copy(alpha = 0.08f))
        )

        when (pantalla) {
            "inicio" -> PantallaInicio(
                alComenzar = { pantalla = "menu" },
                alPersonalizar = { pantalla = "personalizar" }
            )

            "menu" -> MenuPrincipal(
                regresar = { pantalla = "inicio" },
                alProductos = { pantalla = "productos" },
                alRegistrar = { pantalla = "registrar" },
                alMovimientos = { pantalla = "movimientos" },
                alConfiguracion = { pantalla = "configuracion" }
            )

            "productos" -> PantallaProductos(
                categorias = categorias,
                regresar = { pantalla = "menu" },
                seleccionar = {
                    categoriaSeleccionada = it
                    pantalla = "categoria"
                }
            )

            "categoria" -> PantallaCategoria(
                categoria = categoriaSeleccionada,
                productos = productos.filter {
                    it.categoria == categoriaSeleccionada
                },
                regresar = { pantalla = "productos" }
            )

            "registrar" -> PantallaRegistrar(
                categorias = categorias,
                guardar = { nombre, categoria, cantidad, fecha, precio ->
                    if (nombre.isNotBlank() && cantidad > 0) {
                        productos.add(
                            Producto(
                                nombre = nombre,
                                categoria = categoria,
                                cantidad = cantidad,
                                fechaEntrada = fecha,
                                precio = precio
                            )
                        )

                        val horaActual = SimpleDateFormat(
                            "HH:mm",
                            Locale.getDefault()
                        ).format(Date())

                        val fechaActual = SimpleDateFormat(
                            "dd/MM/yyyy",
                            Locale.getDefault()
                        ).format(Date())

                        movimientos.add(
                            Movimiento(
                                hora = horaActual,
                                fecha = fechaActual,
                                categoria = categoria,
                                articulo = nombre,
                                cantidad = cantidad
                            )
                        )
                    }
                },
                regresar = { pantalla = "menu" }
            )

            "movimientos" -> PantallaMovimientos(
                movimientos = movimientos,
                regresar = { pantalla = "menu" }
            )

            "configuracion" -> PantallaConfiguracion(
                usuario = usuarioGuardado,
                guardar = { nuevoUsuario ->
                    usuarioGuardado = nuevoUsuario
                },
                regresar = { pantalla = "menu" }
            )

            "personalizar" -> PantallaPersonalizar(
                imagen = imagenFondo,
                opacidad = opacidad,
                cambiarOpacidad = { opacidad = it },
                elegirImagen = {
                    selectorImagen.launch(arrayOf("image/*"))
                },
                guardar = {
                    preferencias.edit()
                        .putString("fondo_uri", fondoUri)
                        .putFloat("fondo_opacidad", opacidad)
                        .apply()
                },
                restaurar = {
                    fondoUri = null
                    opacidad = 0.35f
                    preferencias.edit()
                        .remove("fondo_uri")
                        .putFloat("fondo_opacidad", 0.35f)
                        .apply()
                },
                regresar = { pantalla = "inicio" }
            )
        }
    }
}

@Composable
fun Titulo(texto: String) {
    Text(
        text = texto,
        fontSize = 25.sp,
        fontWeight = FontWeight.Bold,
        color = Color(0xFF202020)
    )
}

@Composable
fun BotonMenu(texto: String, accion: () -> Unit) {
    Button(
        onClick = accion,
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 6.dp),
        colors = ButtonDefaults.buttonColors(
            containerColor = Color(0xFF263A59)
        )
    ) {
        Text(texto, fontSize = 17.sp)
    }
}

@Composable
fun Panel(
    contenido: @Composable ColumnScope.() -> Unit
) {
    Card(
        modifier = Modifier.fillMaxWidth(),
        shape = RoundedCornerShape(16.dp),
        colors = CardDefaults.cardColors(
            containerColor = Color.White.copy(alpha = 0.88f)
        )
    ) {
        Column(
            modifier = Modifier.padding(16.dp),
            content = contenido
        )
    }
}

@Composable
fun PantallaInicio(
    alComenzar: () -> Unit,
    alPersonalizar: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Panel {
            Text(
                "AlmacenApp",
                fontSize = 34.sp,
                fontWeight = FontWeight.Bold,
                modifier = Modifier.align(Alignment.CenterHorizontally)
            )

            Spacer(modifier = Modifier.height(22.dp))

            BotonMenu("Comenzar", alComenzar)
            BotonMenu("Personalizar apariencia", alPersonalizar)
        }
    }
}

@Composable
fun MenuPrincipal(
    regresar: () -> Unit,
    alProductos: () -> Unit,
    alRegistrar: () -> Unit,
    alMovimientos: () -> Unit,
    alConfiguracion: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(22.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Panel {
            Titulo("Menú principal")
            Spacer(modifier = Modifier.height(15.dp))

            BotonMenu("Productos", alProductos)
            BotonMenu("Registrar", alRegistrar)
            BotonMenu("Movimientos", alMovimientos)
            BotonMenu("Configuración", alConfiguracion)
            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaProductos(
    categorias: List<String>,
    regresar: () -> Unit,
    seleccionar: (String) -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp)
    ) {
        Panel {
            Titulo("Productos")
            Spacer(modifier = Modifier.height(10.dp))

            LazyColumn(
                modifier = Modifier.weight(1f, fill = false)
            ) {
                items(categorias) { categoria ->
                    BotonMenu(categoria) {
                        seleccionar(categoria)
                    }
                }
            }

            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaCategoria(
    categoria: String,
    productos: List<Producto>,
    regresar: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp)
    ) {
        Panel {
            Titulo(categoria)
            Spacer(modifier = Modifier.height(10.dp))

            if (productos.isEmpty()) {
                Text("Todavía no hay artículos registrados.")
            } else {
                LazyColumn(
                    modifier = Modifier.weight(1f, fill = false)
                ) {
                    items(productos) { producto ->
                        HorizontalDivider()
                        Text(
                            "Artículo: ${producto.nombre}",
                            fontWeight = FontWeight.Bold
                        )
                        Text("Cantidad: ${producto.cantidad}")
                        Text("Fecha de entrada: ${producto.fechaEntrada}")
                        Text("Precio: $${producto.precio}")
                        Spacer(modifier = Modifier.height(10.dp))
                    }
                }
            }

            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaRegistrar(
    categorias: List<String>,
    guardar: (String, String, Int, String, Double) -> Unit,
    regresar: () -> Unit
) {
    var nombre by remember { mutableStateOf("") }
    var categoria by remember { mutableStateOf(categorias.first()) }
    var cantidad by remember { mutableStateOf("") }
    var fecha by remember { mutableStateOf("") }
    var precio by remember { mutableStateOf("") }
    var mensaje by remember { mutableStateOf("") }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp)
    ) {
        Panel {
            Titulo("Registrar artículo")

            Spacer(modifier = Modifier.height(10.dp))

            OutlinedTextField(
                value = nombre,
                onValueChange = { nombre = it },
                label = { Text("Nombre o descripción del artículo") },
                modifier = Modifier.fillMaxWidth()
            )

            Spacer(modifier = Modifier.height(8.dp))

            Text("Categoría")
            var menuAbierto by remember { mutableStateOf(false) }

            Box {
                OutlinedButton(
                    onClick = { menuAbierto = true },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(categoria)
                }

                DropdownMenu(
                    expanded = menuAbierto,
                    onDismissRequest = { menuAbierto = false }
                ) {
                    categorias.forEach { opcion ->
                        DropdownMenuItem(
                            text = { Text(opcion) },
                            onClick = {
                                categoria = opcion
                                menuAbierto = false
                            }
                        )
                    }
                }
            }

            OutlinedTextField(
                value = cantidad,
                onValueChange = { cantidad = it },
                label = { Text("Cantidad") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = fecha,
                onValueChange = { fecha = it },
                label = { Text("Fecha de entrada") },
                placeholder = { Text("DD/MM/AAAA") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = precio,
                onValueChange = { precio = it },
                label = { Text("Precio por artículo") },
                modifier = Modifier.fillMaxWidth()
            )

            Spacer(modifier = Modifier.height(10.dp))

            if (mensaje.isNotBlank()) {
                Text(mensaje, color = Color(0xFFB00020))
            }

            BotonMenu("Guardar artículo") {
                val cantidadNumero = cantidad.toIntOrNull()
                val precioNumero = precio.toDoubleOrNull()

                if (
                    nombre.isBlank() ||
                    cantidadNumero == null ||
                    cantidadNumero <= 0 ||
                    precioNumero == null ||
                    fecha.isBlank()
                ) {
                    mensaje = "Revisa los datos. La cantidad y el precio deben ser válidos."
                } else {
                    guardar(
                        nombre,
                        categoria,
                        cantidadNumero,
                        fecha,
                        precioNumero
                    )

                    nombre = ""
                    cantidad = ""
                    fecha = ""
                    precio = ""
                    mensaje = "Artículo registrado correctamente."
                }
            }

            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaMovimientos(
    movimientos: List<Movimiento>,
    regresar: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp)
    ) {
        Panel {
            Titulo("Movimientos")
            Spacer(modifier = Modifier.height(10.dp))

            if (movimientos.isEmpty()) {
                Text("Todavía no hay movimientos registrados.")
            } else {
                LazyColumn(
                    modifier = Modifier.weight(1f, fill = false)
                ) {
                    items(movimientos.reversed()) { movimiento ->
                        HorizontalDivider()
                        Text(
                            "Hora: ${movimiento.hora}",
                            fontWeight = FontWeight.Bold
                        )
                        Text("Fecha: ${movimiento.fecha}")
                        Text("Artículo: ${movimiento.categoria} - ${movimiento.articulo}")
                        Text(
                            "Movimiento: ${movimiento.tipo} de " +
                                    "${movimiento.cantidad} artículos"
                        )
                        Spacer(modifier = Modifier.height(12.dp))
                    }
                }
            }

            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaConfiguracion(
    usuario: Usuario?,
    guardar: (Usuario) -> Unit,
    regresar: () -> Unit
) {
    var nombre by remember(usuario) {
        mutableStateOf(usuario?.nombre ?: "")
    }
    var numero by remember(usuario) {
        mutableStateOf(usuario?.numero ?: "")
    }
    var empresa by remember(usuario) {
        mutableStateOf(usuario?.empresa ?: "Sears")
    }
    var cumpleanos by remember(usuario) {
        mutableStateOf(usuario?.cumpleanos ?: "")
    }
    var menuEmpresa by remember { mutableStateOf(false) }

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp)
    ) {
        Panel {
            Titulo("Configuración")
            Spacer(modifier = Modifier.height(10.dp))

            OutlinedTextField(
                value = nombre,
                onValueChange = { nombre = it },
                label = { Text("Nombre del empleado") },
                modifier = Modifier.fillMaxWidth()
            )

            OutlinedTextField(
                value = numero,
                onValueChange = { numero = it },
                label = { Text("Número de empleado") },
                modifier = Modifier.fillMaxWidth()
            )

            Text("Empresa")
            Box {
                OutlinedButton(
                    onClick = { menuEmpresa = true },
                    modifier = Modifier.fillMaxWidth()
                ) {
                    Text(empresa)
                }

                DropdownMenu(
                    expanded = menuEmpresa,
                    onDismissRequest = { menuEmpresa = false }
                ) {
                    listOf("Sears", "Coppel").forEach { opcion ->
                        DropdownMenuItem(
                            text = { Text(opcion) },
                            onClick = {
                                empresa = opcion
                                menuEmpresa = false
                            }
                        )
                    }
                }
            }

            OutlinedTextField(
                value = cumpleanos,
                onValueChange = { cumpleanos = it },
                label = { Text("Fecha de cumpleaños") },
                placeholder = { Text("DD/MM/AAAA") },
                modifier = Modifier.fillMaxWidth()
            )

            Spacer(modifier = Modifier.height(10.dp))

            BotonMenu("Guardar usuario") {
                if (
                    nombre.isNotBlank() &&
                    numero.isNotBlank() &&
                    cumpleanos.isNotBlank()
                ) {
                    guardar(
                        Usuario(
                            nombre = nombre,
                            numero = numero,
                            empresa = empresa,
                            cumpleanos = cumpleanos
                        )
                    )
                }
            }

            if (usuario != null) {
                HorizontalDivider()
                Text("Usuario guardado", fontWeight = FontWeight.Bold)
                Text("Nombre: ${usuario.nombre}")
                Text("Número: ${usuario.numero}")
                Text("Empresa: ${usuario.empresa}")
                Text("Cumpleaños: ${usuario.cumpleanos}")
            }

            BotonMenu("Regresar", regresar)
        }
    }
}

@Composable
fun PantallaPersonalizar(
    imagen: ImageBitmap?,
    opacidad: Float,
    cambiarOpacidad: (Float) -> Unit,
    elegirImagen: () -> Unit,
    guardar: () -> Unit,
    restaurar: () -> Unit,
    regresar: () -> Unit
) {
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(20.dp),
        verticalArrangement = Arrangement.Center
    ) {
        Panel {
            Titulo("Personalizar apariencia")

            Spacer(modifier = Modifier.height(12.dp))

            Text("Vista previa del fondo")

            if (imagen != null) {
                Image(
                    bitmap = imagen,
                    contentDescription = "Vista previa",
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(180.dp),
                    contentScale = ContentScale.Crop
                )
            } else {
                Box(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(120.dp)
                        .background(Color.LightGray),
                    contentAlignment = Alignment.Center
                ) {
                    Text("Fondo original")
                }
            }

            Spacer(modifier = Modifier.height(12.dp))

            BotonMenu("Elegir fotografía del dispositivo", elegirImagen)

            Text(
                "Opacidad del fondo: ${(opacidad * 100).toInt()}%",
                fontWeight = FontWeight.Bold
            )

            Slider(
                value = opacidad,
                onValueChange = cambiarOpacidad,
                valueRange = 0f..1f
            )

            Text(
                "Un valor bajo hace que la imagen sea más tenue. " +
                        "Un valor alto la hace más visible."
            )

            Spacer(modifier = Modifier.height(8.dp))

            BotonMenu("Guardar cambios", guardar)
            BotonMenu("Restaurar fondo original", restaurar)
            BotonMenu("Regresar", regresar)
        }
    }
}
