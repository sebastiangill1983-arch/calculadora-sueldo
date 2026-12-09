# Mi Recibo · Planta

Calculadora de sueldo para los compañeros de planta. Cada uno carga su sueldo básico y lo que trabajó en el mes (sábados, domingos, feriados, horas extras) y la app muestra el **neto estimado a cobrar**, con el detalle armado como un recibo.

🔗 **App online:** https://sebastiangill1983-arch.github.io/calculadora-sueldo/

> ⚠️ **Estimación no oficial.** Es una herramienta personal hecha por un compañero. No reemplaza al recibo de sueldo: ante cualquier diferencia, el recibo manda.

---

## Características

- **Carga rápida del mes** con botones +/–: días trabajados, sábados, domingos, feriados del mes y feriados trabajados.
- **Horas sueltas**: extras al 50% y al 100%, horas simples y horas descontadas.
- **Detalle tipo recibo**: bruto, cada adicional, cada descuento y neto.
- **PIN de 4 dígitos**: se crea una sola vez y se pide cada vez que se abre la app.
- **Datos cifrados** y guardados solo en el celular de cada usuario.
- **Ocultar montos** con un toque, para usar la app con gente alrededor.
- **PWA instalable**: se agrega a la pantalla de inicio y funciona sin conexión.
- **Estimación de Ganancias** con las tablas de ARCA (cálculo acumulado anual).
- **Ajustes editables**: tope de aportes, adicional por feriado, % de horas polvo y cuota sindical.

---

## Reglas de cálculo

Todas salen del **valor hora**:

```
Valor hora = Sueldo básico ÷ 192
```

| Concepto | Cálculo |
|---|---|
| Hora simple | hora × 1 |
| Hora extra 50% | hora × 1,5 |
| Hora extra 100% | hora × 2 |
| Hora polvo | hora × 20% |
| Hora nocturna (normal) | hora × 40% (adicional) |
| Hora extra 50% nocturna | hora × 2,10 |
| Hora extra 100% nocturna | hora × 2,80 |

### Jornadas especiales

| Día | Horas que suma |
|---|---|
| **Sábado** | 7 h al 50% + 2 h al 100% + 2 h simples |
| **Domingo** | 9 h al 100% + 9 h simples |
| **Feriado trabajado** | 9 h al 100% |
| **Feriado del mes** | 1 Adic. Feriado (se cobra se trabaje o no) |

### Horas polvo

Se cuentan **ponderadas** por el factor de la hora extra. Las horas simples no suman.

```
Horas polvo = 9 × días trabajados (lun a vie)
            + horas al 50% × 1,5
            + horas al 100% × 2
```

Las extras nocturnas suman horas polvo igual que su tipo de extra (50% × 1,5 / 100% × 2).

### Otros conceptos

| Concepto | Cálculo |
|---|---|
| Plus vacacional | (básico ÷ 25 − básico ÷ 30) × días de vacaciones |
| Descuento de días | bruto ÷ 30 × días a descontar (bruto antes de este descuento) |
| Adicional variable | promedio de los últimos 6 meses de extras, simples, polvo y nocturnas (suma ÷ 6) |

La app guarda la variable de cada mes al tocar "Nuevo mes" y calcula el promedio; los meses anteriores también se pueden cargar a mano.

### Descuentos

| Concepto | % |
|---|---|
| Jubilación | 11% |
| Ley 19032 (PAMI) | 3% |
| Obra Social + ANSSAL | 3% (2,55% + 0,45%) |

Los aportes se calculan sobre el bruto **con tope** (base máxima imponible, editable en Ajustes). La cuota sindical se carga a mano.

### Impuesto a las Ganancias (estimado)

Se replica el método de retención de 4ta categoría (RG 4003), que es **acumulado en el año**:

```
Base acumulada  = base del recibo anterior + bruto del mes
Deducciones     = (no imponible + deducción especial + cónyuge + hijos) acumulados al mes
                  + otras deducciones de SIRADIG
Impuesto acum.  = escala del art. 94 acumulada al mes, aplicada a (base − deducciones)
Retención del mes = impuesto acumulado de este mes − impuesto acumulado del mes anterior
```

- Usa las tablas de ARCA de 2026: los valores acumulados a agosto y el ajuste semestral por IPC (16,85% en el 2.º semestre) para obtener cualquier mes.
- Cada usuario copia del recibo anterior **un solo número**: la base de la línea "499 - Impuesto Ingresos Personales".
- También se puede desactivar y cargar el monto a mano.
- **No incluye** aguinaldo ni casos especiales. **Las tablas se actualizan en enero y julio**: hay que cambiar el objeto `GAN` en `index.html`.

### Ejemplo (básico de $1.920.000, valor hora $10.000)

| Jornada | Cálculo | Total |
|---|---|---|
| Sábado | 7×15.000 + 2×20.000 + 2×10.000 + 14,5 polvo × 2.000 | **$194.000** |
| Domingo | 9×20.000 + 9×10.000 + 18 polvo × 2.000 | **$306.000** |
| Feriado trabajado | 9×20.000 + 18 polvo × 2.000 | **$216.000** + Adic. Feriado |

---

## Verificación

Las reglas se validaron contra dos fuentes reales:

1. **Planilla de cálculo de horas extras usada en planta**: los totales de sábado, domingo y feriado coinciden **al centavo**.
2. **Un recibo de sueldo real**: las horas polvo coinciden exactas y el neto calculado difiere en **menos de $10** sobre varios millones. La diferencia viene del redondeo del Adicional por Feriado, que la empresa calcula con un promedio.
3. **Ganancias**: con la base acumulada del mismo recibo, la retención estimada quedó a **un 5%** de la real, sin cargar deducciones de SIRADIG.

---

## Privacidad y seguridad

Muchos compañeros prefieren no compartir su sueldo, así que la app está pensada para que **los datos nunca salgan del celular**:

- **No hay servidor, base de datos ni cuentas.** Todo corre en el navegador.
- Los datos se guardan en `localStorage` **cifrados con AES-GCM de 256 bits**.
- La clave se deriva del PIN con **PBKDF2 (SHA-256, 250.000 iteraciones)** y un *salt* aleatorio por usuario.
- El PIN no se guarda en ningún lado: se valida intentando descifrar los datos.
- Después de 5 intentos fallidos, la app espera 30 segundos.
- Si la app queda más de 5 minutos en segundo plano, vuelve a pedir el PIN.
- **"Olvidé mi PIN"** borra los datos y permite crear uno nuevo. No hay forma de recuperar el anterior, por diseño.

> Un PIN de 4 dígitos protege bien del acceso casual al celular, pero no de alguien con conocimientos técnicos y acceso prolongado al dispositivo desbloqueado.

---

## Tecnologías

- HTML, CSS y JavaScript puro, sin frameworks ni dependencias.
- **Web Crypto API** para el cifrado.
- **PWA**: Web App Manifest + Service Worker (estrategia *network first* con caché de respaldo).
- Publicada con **GitHub Pages**.

---

## Estructura

```
calculadora-sueldo/
├── index.html            # App completa (interfaz, cálculo, PIN y cifrado)
├── manifest.json         # Datos para instalarla como app
├── sw.js                 # Service worker (funcionamiento sin conexión)
├── icon-192.png          # Ícono de la app
├── icon-512.png          # Ícono de la app (alta resolución)
└── apple-touch-icon.png  # Ícono para iPhone
```

---

## Cómo instalarla en el celular

- **Android (Chrome):** abrir el link → menú ⋮ → **Instalar app**.
- **iPhone (Safari):** abrir el link → botón Compartir → **Agregar a inicio**.

## Cómo publicar una versión nueva

1. Subir los archivos modificados con **Add file → Upload files**.
2. Si cambió `index.html`, subir el número de `VERSION` en `sw.js` (por ejemplo, de `mi-recibo-v2` a `mi-recibo-v3`) para que los celulares descarguen la actualización.

---

## Autor

Hecha por **Sebastián Gill** para los compañeros de planta.
Estudiante de la Tecnicatura en Programación (Teclab).
