# BigData_Tarea4_MongoDB
/**
 * Tarea 4: Almacenamiento y Consultas de Datos en Big Data
 * Estudiantes: Andres David Acosta Cordero y Wilfredo Jose Ortega Muñoz
 * Programa: Ingeniería de Sistemas - UNAD
 * Base de Datos: ecommerce_db
 */

// 1. Selección de la base de datos de trabajo
use ecommerce_db;

// 2. Consulta de Conteo Total
// Permite verificar la integridad de la carga de datos en la colección 'pedidos'
// (Corresponde a tu captura donde el resultado es 3)
db.pedidos.countDocuments({});

// 3. Consulta de Agregación: Suma del valor Total de Ventas
// Utiliza el acumulador $sum para totalizar el campo 'total' de todos los documentos
db.pedidos.aggregate([
    { 
        $group: { 
            _id: null, 
            totalVentas: { $sum: "$total" } 
        } 
    }
]);

// 4. Consulta de Agregación: Promedio de Venta por Pedido
// Utiliza el acumulador $avg para calcular la media aritmética del valor de los pedidos
db.pedidos.aggregate([
    { 
        $group: { 
            _id: null, 
            promedioVenta: { $avg: "$total" } 
        } 
    }
]);

// 5. Consulta de Agregación: Cantidad de Pedidos por Usuario
// Agrupa los pedidos según el ID del usuario y cuenta cuántos registros existen por cada uno
db.pedidos.aggregate([
    { 
        $group: { 
            _id: "$usuario_id", 
            cantidadPedidos: { $sum: 1 } 
        } 
    }
]);

// 6. Consulta Avanzada: Identificación del Producto Líder (Más Vendido)
// Realiza un $unwind para desglosar el array de productos y sumar sus cantidades individuales
db.pedidos.aggregate([
    { $unwind: "$productos" },
    { 
        $group: { 
            _id: "$productos.producto_id", 
            totalUnidadesVendidas: { $sum: "$productos.cantidad" } 
        } 
    },
    { $sort: { totalUnidadesVendidas: -1 } },
    { $limit: 1 }
]);

// 7. Consulta de Filtrado (Simulación de búsqueda operativa)
// Recupera los datos de un pedido específico mediante su identificador único de usuario
db.pedidos.find({ "usuario_id": "U001" });
