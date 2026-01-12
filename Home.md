Welcome to the leilani wiki!
<?php
$conexion = new mysqli("localhost", "root", "", "geolocalizacion_db");
if ($conexion->connect_error) {
die("Error en la conexión: " . $conexion->connect_error);
}
$direccion = $_POST['direccion'];
$codigo_postal = $_POST['codigo_postal'];
$latitud = $_POST['latitud'];
$longitud = $_POST['longitud'];
$fecha_reporte = $_POST['fecha_reporte'];
$sql = "INSERT INTO reportes (direccion, codigo_postal, latitud, longitud, fecha_reporte)
VALUES ('$direccion', '$codigo_postal', '$latitud', '$longitud', '$fecha_reporte')";
if ($conexion->query($sql) === TRUE) {
echo "Reporte guardado con éxito. <br>";
echo "<a href='ver.php'>Ver reportes</a>";
} else {
echo "Error al guardar: " . $conexion->error;
}
$conexion->close();
?>