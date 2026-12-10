# Guía de defensa del core + retos en vivo (UFix)

Hecha a partir de tu código real (rama `feat/ranking-general`). Léela en este orden: 1 → 2 → 3 y luego practica los ejercicios de la sección 7.

---

## 1. Qué decir en la defensa (pitch de 60 segundos)

> "UFix conecta clientes que necesitan reparar un electrodoméstico con empresas de servicio técnico.
> El **core** es el ranking mensual de técnicos y los bonos escalonados: cada empresa define cuántos casos
> y qué calificación mínima exige, y el sistema calcula quién participa, en qué posición queda y cuánto bono
> le toca (un porcentaje de su sueldo base, solo el escalón más alto).
> Hay 4 roles: admin (datos maestros), cliente (pide y califica), empresa (acepta, asigna, ve ranking, paga bonos)
> y técnico (atiende el caso y ve su desempeño). Todo está en MVC con Rails 8, validado en el servidor y con pruebas."

### Las 5 ideas que tienes que dejar claras
1. **Flujo del caso**: `solicitada → aceptada → asignada → en_camino → en_reparacion → resuelta` (o `cancelada`/`rechazada`). Máquina de estados en `app/models/repair_case.rb`.
2. **Qué cuenta para el ranking**: solo casos `resuelta` cuya fecha `resuelta_at` cae en el mes (no cuando se pidió).
3. **Quién participa en el bono**: calificación promedio ≥ `min_calificacion` **y** casos ≥ `min_casos_participar` (los dos a la vez, configurables por empresa; por defecto 4,2 y 20).
4. **Orden**: más casos primero; si empatan, mejor calificación; si empatan en ambos, comparten posición. Hay **ranking general** (todos) y **ranking del bono** (solo quienes cumplen).
5. **Dinero**: escalón más alto alcanzado × sueldo base. No se acumulan. El `BonusPayment` guarda una **copia** del cálculo (snapshot) para que el historial no cambie si luego cambian las reglas. UFix solo registra, no mueve dinero.

### Demo sugerida (5–6 min)
Arranca con `bin/rails server` (dentro de Ubuntu/WSL).

| Paso | Usuario | Qué mostrar |
|---|---|---|
| 1 | `cliente1` / `demo123` | Crear solicitud (dropdown provincia → ciudad → empresa), ver la línea de tiempo |
| 2 | `empresa1` / `demo123` | Aceptar la solicitud, asignar técnico |
| 3 | `tecnico1` / `demo123` | Salir → iniciar → resolver con informe, subir evidencias |
| 4 | `cliente1` | Calificar el caso (esto actualiza la reputación de la empresa) |
| 5 | `empresa1` | **Ranking**: elige un mes pasado con datos (ej. octubre). Muestra las 3 tablas: general / aplican al bono / no aplican. Señala a Lucía: 24 casos pero nota 3,88 → fuera |
| 6 | `empresa1` | Escalones y requisitos: cambia un requisito y muestra cómo cambia el ranking. Registra un pago de un mes cerrado |
| 7 | `admin` / `admin123` | (Si hay tiempo) RUC inválido `1790001238001` rechazado en el servidor; control de acceso |

Si algo falla en vivo: no te disculpes, di "esto lo cubre el test X" y abre la consola (`bin/rails console`).

---

## 2. Mapa del código (los archivos que debes poder explicar)

| Archivo | Para qué sirve | Frase para decir |
|---|---|---|
| `app/models/monthly_ranking.rb` | **El corazón.** Calcula ranking, participación, escalón y bono. No es tabla: es un objeto Ruby que se calcula al pedirlo | "Lo calculo al vuelo para que nunca esté desactualizado" |
| `app/models/repair_case.rb` | Caso + flujo de estados + validaciones + feedback | "Cada transición es un método (`aceptar!`, `asignar!`, `resolver!`) que valida el estado de origen" |
| `app/models/bonus_tier.rb` | Escalón: casos mínimos + porcentaje. `monto_para(sueldo)` | "Valido que más casos pague más porcentaje" |
| `app/models/bonus_payment.rb` | Constancia de pago, un pago por técnico y mes, solo mes cerrado | "`registrar` reutiliza `MonthlyRanking` y guarda un snapshot" |
| `app/models/company.rb` | Requisitos de participación, reputación, `disponibles_para` | |
| `app/models/user.rb` | 4 roles, `has_secure_password`, cédula válida, sueldo solo técnicos | |
| `app/controllers/empresa/base_controller.rb` | Todos los controladores de empresa heredan; fija `@company` | "Todo se consulta desde `@company`: una empresa nunca ve datos de otra" |
| `app/controllers/concerns/periodo_mensual.rb` | Filtro `?mes=2026-10`, nunca futuro ni inválido | |
| `config/routes.rb` | `namespace :admin / :cliente / :empresa / :tecnico` | |
| `app/validators/*` | Cédula (módulo 10) y RUC (módulo 11) | |
| `docs/REGLAS_RANKING_Y_BONOS.md` | Reglas de negocio sin ambigüedad | Tu mejor apoyo para explicar |

### Cómo funciona `MonthlyRanking#construir` (explícalo así)
1. Agrupa los casos resueltos del mes por técnico → conteos y promedios (`group(:technician_id).count / .average`).
2. Arma una `Row` por técnico con sus motivos de no participación (`motivos_para`). Si `motivos` está vacío, **participa**.
3. Escalón = `escalones.find { |e| e.casos_minimos <= resueltos }` sobre la lista ordenada de mayor a menor → el primero que cumple es el más alto.
4. Ordena con `POR_MEJOR = [-resueltos, -promedio, nombre]` (el signo menos sirve para orden descendente).
5. `asignar_posiciones` da posiciones "de competencia": 1, 1, 3 (los empatados comparten).

---

## 2b. Archivos que debes tener abiertos al explicar el core

Abre estas pestañas **antes** de entrar, en este orden (de izquierda a derecha). Así puedes saltar de una a otra mientras hablas.

| # | Pestaña (archivo) | Qué señalar (líneas aprox.) |
|---|---|---|
| 1 | `docs/REGLAS_RANKING_Y_BONOS.md` | Tu guion: las 6 secciones de reglas y el ejemplo de TecniFrío (sección 6) |
| 2 | `db/schema.rb` | Tablas `repair_cases`, `bonus_tiers`, `bonus_payments`, `companies`, `users`: de aquí salen los datos del ranking |
| 3 | `config/routes.rb` | Los 4 `namespace` (`admin`, `cliente`, `empresa`, `tecnico`) y `get "ranking"` dentro de `empresa` |
| 4 | `app/models/repair_case.rb` | `FLUJO` (línea 16, los estados), `aceptar!` (96), `asignar!` (114), `resolver!` (137: guarda `resuelta_at`), `calificar!` (150), `empresa_puede_atender` (181) |
| 5 | `app/models/company.rb` | Requisitos `min_calificacion` / `min_casos_participar` (líneas 24-25), `disponibles_para` (39), `recalcular_reputacion!` (52) |
| 6 | `app/models/bonus_tier.rb` | `monto_para` (18) y `porcentaje_crece_con_los_casos` (27) |
| 7 | **`app/models/monthly_ranking.rb`** | **El principal.** `Row` (13), `motivos_para` (87), `construir` (104), `escalones.find` (120), `POR_MEJOR` (138), `asignar_posiciones` (141) |
| 8 | `app/models/bonus_payment.rb` | `registrar` (23) y `periodo_cerrado` (52): reutiliza `MonthlyRanking` y guarda el snapshot |
| 9 | `app/controllers/empresa/base_controller.rb` | `@company = current_user.company`: aislamiento entre empresas |
| 10 | `app/controllers/empresa/rankings_controller.rb` | Solo 3 líneas: crea `MonthlyRanking` y lo pasa a la vista |
| 11 | `app/views/empresa/rankings/index.html.erb` | Las 3 tablas (`#ranking-general`, `#ranking-bono`, no aplican) |
| 12 | `test/models/monthly_ranking_test.rb` | Pruebas del ranking (empates, requisitos, escalones) |

Pestañas de apoyo (ábrelas solo si te las piden):

| Si preguntan por… | Abre |
|---|---|
| Control de acceso por rol | `app/controllers/application_controller.rb` (`require_login`) y `app/controllers/empresa/base_controller.rb` |
| Filtro por mes | `app/controllers/concerns/periodo_mensual.rb` |
| Cédula / RUC | `app/validators/ecuador_documento.rb` |
| Qué ve el técnico | `app/controllers/tecnico/desempeno_controller.rb` y `app/views/tecnico/desempeno/index.html.erb` |
| Qué hace el cliente | `app/controllers/cliente/repair_cases_controller.rb` |
| Cómo se registra un pago | `app/controllers/empresa/bonus_payments_controller.rb` |
| Escalones y requisitos (formularios) | `app/controllers/empresa/bonus_tiers_controller.rb` y `app/views/empresa/bonus_tiers/index.html.erb` |
| Ciclo completo probado | `test/integration/ciclo_completo_test.rb` |

### Recorrido sugerido al explicar (≈ 3 min)
1. **Reglas** (pestaña 1): "esto es lo que el sistema debe cumplir".
2. **Datos** (2): "un caso resuelto tiene técnico, calificación y `resuelta_at`".
3. **Flujo del caso** (4): "el técnico llama `resolver!` y ahí queda la fecha que cuenta para el mes".
4. **Ranking** (7): baja desde `construir` → `motivos_para` → `escalones.find` → `POR_MEJOR`.
5. **Bono** (6 y 8): `monto_para` y `registrar`.
6. **Pantalla** (11): muestra el resultado en el navegador comparándolo con la tabla de reglas.
7. **Seguridad** (9): una empresa solo ve lo suyo.

---

## 3. Preguntas probables y respuestas cortas

- **¿Por qué `MonthlyRanking` no es un modelo de base de datos?** Porque es derivado: se calcula de `repair_cases`. Guardarlo duplicaría datos y se desactualizaría al calificar un caso. Solo se guarda lo que debe ser histórico: `BonusPayment`.
- **¿Por qué el pago guarda porcentaje, sueldo y monto si ya se pueden calcular?** Snapshot: si la empresa cambia sus escalones después, el pago pasado no debe cambiar.
- **¿Qué pasa si dos técnicos empatan?** Mismos casos y misma nota → misma posición (1, 1, 3).
- **¿Y si nadie calificó?** `promedio` es `nil` → "sin calificaciones" → no participa (no se puede verificar la nota).
- **¿Por qué solo el escalón más alto?** Regla de negocio: bonos no acumulables. Código: `find` sobre escalones de mayor a menor.
- **¿Cómo evitas que una empresa vea datos de otra?** `@company = current_user.company` en `Empresa::BaseController` y todas las consultas salen de `@company.…`. Además `@company.bonus_tiers.find(params[:id])` da 404 si el id es de otra empresa.
- **¿Cómo proteges las rutas?** `before_action :require_login` global en `ApplicationController` + un `require_<rol>` por cada namespace.
- **¿Qué validas en el servidor?** Cédula, RUC, estados válidos del caso, que el técnico sea de la empresa, que la empresa atienda esa ciudad y ese electrodoméstico, calificación 1–5 solo si está resuelto, imágenes (tipo y tamaño).
- **¿Cómo pruebas?** `bin/rails test` (README: 100 pruebas). Hay test de modelo del ranking (`test/models/monthly_ranking_test.rb`), de bonos, de acceso por rol y un test de ciclo completo (`test/integration/ciclo_completo_test.rb`).
- **¿Qué es MVC aquí?** Modelo = reglas y datos; Controlador = recibe la petición y decide qué mostrar; Vista = ERB. La lógica pesada está en el modelo, no en el controlador ("fat model, skinny controller").
- **¿Qué mejorarías?** Panel de admin con ranking global por empresa (está en "Próximos pasos"), notificaciones, paginación, cachear el ranking de meses cerrados.

---

## 4. Ruby que necesitas para leer (y escribir) tu código

```ruby
# Variables y strings
nombre = "Juan"                    # sin tipo, sin ;
"Hola #{nombre}"                   # interpolación (solo con comillas dobles)

# Símbolos y hashes
status: "activa"                   # clave simbólica  ==  :status => "activa"
{ nombre: "Juan", edad: 30 }       # hash
persona[:nombre]                   # leer

# Arreglos y bloques  (lo que MÁS vas a usar)
numeros = [1, 2, 3]
numeros.map { |n| n * 2 }          # => [2, 4, 6]       transforma
numeros.select { |n| n > 1 }       # => [2, 3]          filtra
numeros.find { |n| n > 1 }         # => 2               primero que cumple
numeros.sum                        # => 6
numeros.sort_by { |n| -n }         # orden descendente
numeros.partition(&:even?)         # => [[2], [1, 3]]   separa en dos grupos
%w[ a b c ]                        # => ["a", "b", "c"]

# Métodos
def doble(n)                       # la última línea es el return
  n * 2
end
def participa? = motivos.empty?    # método de una línea; el ? indica que devuelve true/false
def cancelar!                      # el ! indica que "hace algo fuerte" (modifica/lanza error)

# Condiciones
return false unless cancelable?    # "unless" = "if not"
x = valor || "por defecto"         # si valor es nil/false usa el otro
@filas ||= construir               # calcula una sola vez y lo guarda
persona&.nombre                    # si persona es nil devuelve nil en vez de error

# nil y presencia (Rails)
texto.blank?  texto.present?  texto.presence
```

### Lo de Rails que se repite en tu proyecto
```ruby
# Modelo
belongs_to :company                          # esta tabla tiene company_id
has_many :bonus_tiers                        # una empresa tiene muchos escalones
validates :nombre, presence: true, length: { maximum: 40 }
validates :porcentaje, numericality: { greater_than: 0, less_than_or_equal_to: 100 }
scope :activas, -> { where(status: "activa") }   # consulta con nombre

# Consultas (ActiveRecord)
Company.find(1)                               # por id (error si no existe)
Company.where(status: "activa")               # filtra
Company.where(status: "activa").order(:nombre)
Company.where.not(calificacion: nil)
repair_cases.group(:technician_id).count      # => { 5 => 12, 7 => 30 }
repair_cases.average(:calificacion)
company.bonus_tiers.create!(nombre: "Oro", casos_minimos: 60, porcentaje: 15)

# Controlador (el patrón de siempre)
def create
  @tier = @company.bonus_tiers.new(tier_params)
  if @tier.save
    redirect_to empresa_bonus_tiers_path, notice: "Escalón creado"
  else
    render :new, status: :unprocessable_entity
  end
end
def tier_params
  params.require(:bonus_tier).permit(:nombre, :casos_minimos, :porcentaje)   # strong params
end
```

```erb
<%# Vista ERB: <% ... %> ejecuta, <%= ... %> imprime %>
<% @escalones.each do |e| %>
  <td><%= e.nombre %></td>
<% end %>
<%= link_to "Editar", edit_empresa_bonus_tier_path(e), class: "btn btn--sm" %>
<%= form_with model: [ :empresa, tier ] do |f| %> ... <% end %>
```

---

## 5. Comandos que debes saber de memoria (dentro de Ubuntu/WSL)

```bash
cd ~/Ing.Web/PaginaWebGabo
bin/rails server                     # levantar la app
bin/rails console                    # probar Ruby/consultas con la BD real (tu mejor amigo)
bin/rails routes | grep empresa      # ver rutas y sus nombres (*_path)
bin/rails generate migration AddXToY x:string   # crear migración
bin/rails db:migrate                 # aplicar migraciones
bin/rails db:rollback                # deshacer la última
bin/rails test                       # todas las pruebas
bin/rails test test/models/monthly_ranking_test.rb   # un archivo
bin/rails db:seed                    # recargar datos de demo
```

Dentro de `bin/rails console`, para probar el core:
```ruby
c = Company.first
r = MonthlyRanking.new(c, Date.new(2026, 10, 1))
r.filas.map { |f| [f.technician.nombre_completo, f.resueltos, f.promedio, f.posicion, f.bono] }
r.participantes.size
r.total_bonos
```

---

## 6. Retos probables: qué comando correr y en qué archivo escribir

> Regla de oro: **copia un patrón que ya existe** y cámbiale los nombres.
> Los comandos van en la **terminal de Ubuntu/WSL**, parado en `~/Ing.Web/PaginaWebGabo`.
> Cada reto es una tabla de pasos: **dónde** (terminal o archivo) y **qué** poner.

### Reto A. "Agrega un campo a una tabla" (ej. `telefono` al usuario)

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Terminal | `bin/rails generate migration AddTelefonoToUsers telefono:string` |
| 2 | Terminal | `bin/rails db:migrate` |
| 3 | `app/models/user.rb` (junto a las otras `validates`, ~línea 31) | `validates :telefono, format: { with: /\A[0-9+\-\s()]{7,20}\z/, message: "solo admite números" }, allow_blank: true` |
| 4 | `app/controllers/admin/users_controller.rb` (`permit`, línea ~67) | agrega `:telefono` a la lista de `permit(...)` |
| 5 | `app/views/admin/users/_form.html.erb` | copia un bloque `<div class="field">` y usa `<%= f.label :telefono %>` + `<%= f.text_field :telefono %>` |
| 6 | `app/views/admin/users/index.html.erb` | agrega `<th>Teléfono</th>` y `<td><%= usuario.telefono %></td>` (usa el nombre de variable que ya tenga el `each`) |

Verifica: abre `/admin/users`, edita un usuario, guarda.

### Reto B. "Agrega una tabla nueva con CRUD" (ej. `Brand` = marcas)

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Terminal | `bin/rails generate model Brand nombre:string activo:boolean` |
| 2 | `db/migrate/<fecha>_create_brands.rb` | `t.string :nombre, null: false` · `t.boolean :activo, null: false, default: true` · después del bloque `create_table`: `add_index :brands, :nombre, unique: true` |
| 3 | Terminal | `bin/rails db:migrate` |
| 4 | `app/models/brand.rb` | `validates :nombre, presence: true, length: { maximum: 60 }, uniqueness: { case_sensitive: false }` |
| 5 | `config/routes.rb`, dentro de `namespace :admin do` (junto a `resources :cities`) | `resources :brands, except: :show` |
| 6 | Terminal | `cp app/controllers/admin/appliance_types_controller.rb app/controllers/admin/brands_controller.rb` |
| 7 | `app/controllers/admin/brands_controller.rb` | reemplaza `ApplianceType`→`Brand`, `appliance_types`→`brands`, `appliance_type`→`brand`, `@appliance_type`→`@brand` (Ctrl+H en el editor). Revisa que no quede ninguna referencia a `company_appliance_types` |
| 8 | Terminal | `mkdir app/views/admin/brands && cp app/views/admin/appliance_types/* app/views/admin/brands/` |
| 9 | `app/views/admin/brands/` (los 4 archivos: `index`, `new`, `edit`, `_form`) | mismo reemplazo de nombres y cambia los textos ("Electrodoméstico" → "Marca") |
| 10 | `app/views/shared/_navbar.html.erb` (bloque `if current_user.admin?`) | `<%= nav_link "Marcas", admin_brands_path %>` |

Verifica: `bin/rails routes | grep brand` y abre `/admin/brands`.

**Si además piden relacionarla** (ej. cada caso tiene una marca):

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Terminal | `bin/rails generate migration AddBrandToRepairCases brand:references` y luego `bin/rails db:migrate` |
| 2 | `app/models/repair_case.rb` (junto a los `belongs_to`, línea ~25) | `belongs_to :brand, optional: true` |
| 3 | `app/models/brand.rb` | `has_many :repair_cases, dependent: :restrict_with_error` |
| 4 | `app/controllers/cliente/repair_cases_controller.rb` (`permit`, línea ~76) | agrega `:brand_id` junto a `:appliance_type_id` |
| 5 | `app/views/cliente/repair_cases/new.html.erb` | `<%= f.collection_select :brand_id, Brand.where(activo: true), :id, :nombre, include_blank: "Selecciona" %>` |

### Reto C. "Cambia lo que muestra el ranking" (solo vistas, sin migración)

| Pedido | Archivo | Qué hacer |
|---|---|---|
| Solo el Top 3 del bono | `app/views/empresa/rankings/index.html.erb` (tabla `#ranking-bono`) | cambia `@ranking.participantes.each` por `@ranking.participantes.first(3).each` |
| Columna con el bono en dinero en el ranking general | mismo archivo, tabla `#ranking-general` | agrega `<th>Bono</th>` y `<td><%= number_to_currency(fila.bono) %></td>` |
| Card nueva con la nota promedio de la empresa | mismo archivo, dentro de `<div class="stats">` | copia un `<div class="stat">` y usa `<%= @ranking.promedio_general || "—" %>` |
| Mostrar el mejor técnico del mes | `app/models/monthly_ranking.rb` | `def mejor = participantes.first&.technician` y en la vista `<%= @ranking.mejor&.nombre_completo %>` |
| Tabla con los pagos del mes | `app/controllers/empresa/rankings_controller.rb` | `@pagos = @company.bonus_payments.where(periodo: periodo).includes(:technician)`; en la vista copia la tabla de pagos de `app/views/empresa/bonus_tiers/index.html.erb` |

### Reto D. "Cambia una regla del ranking o del bono"

| Pedido | Archivo y línea | Cambio |
|---|---|---|
| Desempate por nombre y no por calificación | `app/models/monthly_ranking.rb` ~138 (`POR_MEJOR`) | `[ -fila.resueltos, fila.technician.nombre_completo.to_s ]` |
| Nota estricta (mayor, no mayor o igual) | `app/models/monthly_ranking.rb` ~91 (`motivos_para`) | `elsif promedio <= company.min_calificacion` |
| El escalón exige también nota mínima | `app/models/monthly_ranking.rb` ~120 | agrega a la condición del `find`: `&& (promedio.to_f >= 4.5)` |
| Porcentaje máximo 50 % | `app/models/bonus_tier.rb` ~12 | `less_than_or_equal_to: 50` |
| Casos mínimos máximo 200 | `app/models/bonus_tier.rb` ~10 | `less_than_or_equal_to: 200` |
| Bono extra fijo de $20 si la nota es 5 | `app/models/monthly_ranking.rb`, dentro de `Row` (~19) | `def bono = (participa? && tier ? tier.monto_para(sueldo_base) : 0) + (promedio == 5 ? 20 : 0)` |
| Calificación mínima por defecto 4,5 | Terminal + migración | `bin/rails generate migration ChangeDefaultMinCalificacion` y en el archivo: `change_column_default :companies, :min_calificacion, from: 4.2, to: 4.5`; luego `bin/rails db:migrate` |

### Reto E. "Agrega un requisito nuevo a la empresa" (ej. mínimo de calificaciones recibidas)

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Terminal | `bin/rails generate migration AddMinCalificadosToCompanies min_calificados:integer` |
| 2 | `db/migrate/<fecha>_add_min_calificados_to_companies.rb` | `add_column :companies, :min_calificados, :integer, null: false, default: 3` |
| 3 | Terminal | `bin/rails db:migrate` |
| 4 | `app/models/company.rb` (junto a las validaciones, ~línea 25) | `validates :min_calificados, numericality: { only_integer: true, greater_than_or_equal_to: 0 }` |
| 5 | `app/controllers/empresa/requisitos_controller.rb` línea ~15 | agrega `:min_calificados` al `permit` |
| 6 | `app/views/empresa/bonus_tiers/index.html.erb` (formulario de requisitos) | copia un `<div class="field">` y usa `f.number_field :min_calificados` |
| 7 | `app/models/monthly_ranking.rb` (`motivos_para`, ~87) | agrega el parámetro `calificados:` y la línea `motivos << "#{calificados} de #{company.min_calificados} calificaciones" if calificados < company.min_calificados` |
| 8 | `app/models/monthly_ranking.rb` (`construir`, ~117) | en la llamada a `motivos_para` agrega `calificados: calificados.fetch(tecnico.id, 0)` |

### Reto F. "Agrega una validación"

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Modelo que te pidan, junto a las otras `validates` | `validate :direccion_con_numero` |
| 2 | Mismo modelo, en la sección `private` al final | el método de abajo |

```ruby
def direccion_con_numero
  errors.add(:direccion, "debe incluir un número") unless direccion.to_s.match?(/\d/)
end
```

Validaciones de una línea (van directo en el modelo): `validates :campo, numericality: { greater_than: 0 }`, `format: { with: /regex/ }`, `inclusion: { in: [...] }`, `length: { in: 3..30 }`, `uniqueness: true`.

### Reto G. "Agrega un filtro o buscador a un listado"
Ya existe un filtro por estado en solicitudes de la empresa; **se amplía ahí**.

| Paso | Dónde | Qué |
|---|---|---|
| 1 | `app/controllers/empresa/repair_cases_controller.rb`, en `index` (línea ~21-27), antes del `@repair_cases = ...` | `casos = casos.where("falla LIKE ?", "%#{params[:q]}%") if params[:q].present?` (siempre con `?`, nunca interpolar en el SQL) |
| 2 | `app/views/empresa/repair_cases/index.html.erb`, arriba de la tabla | `<%= form_with url: empresa_repair_cases_path, method: :get do %> <%= text_field_tag :q, params[:q] %> <%= submit_tag "Buscar" %> <% end %>` |

### Reto H. "Agrega una acción nueva (botón) a un caso"

| Paso | Dónde | Qué |
|---|---|---|
| 1 | Terminal (solo si guarda un dato nuevo) | `bin/rails generate migration AddPrioridadToRepairCases prioridad:boolean` y `bin/rails db:migrate` |
| 2 | `config/routes.rb`, dentro de `namespace :empresa` → `resources :repair_cases` → `member do` | `patch :priorizar` |
| 3 | `app/controllers/empresa/repair_cases_controller.rb` | `def priorizar` / `caso = @company.repair_cases.find(params[:id])` / `caso.update(prioridad: true)` / `redirect_to empresa_repair_case_path(caso), notice: "Priorizado"` / `end` |
| 4 | Terminal | `bin/rails routes \| grep priorizar` (para ver el nombre exacto del helper) |
| 5 | `app/views/empresa/repair_cases/show.html.erb` | `<%= button_to "Priorizar", priorizar_empresa_repair_case_path(@repair_case), method: :patch %>` (usa el nombre de variable que ya tenga la vista) |

### Reto I. "Agrega una prueba"

| Paso | Dónde | Qué |
|---|---|---|
| 1 | `test/models/bonus_test.rb`, antes del último `end` | ver bloque abajo |
| 2 | Terminal | `bin/rails test test/models/bonus_test.rb` |

```ruby
test "un escalón no puede pagar más de 50 por ciento" do
  tier = BonusTier.new(company: companies(:tecnifrio), nombre: "X", casos_minimos: 5, porcentaje: 60)
  assert_not tier.valid?
  assert tier.errors[:porcentaje].any?
end
```
(Solo funciona si ya hiciste el cambio de "Porcentaje máximo 50 %" del Reto D.)

### Si algo no funciona

| Error | Qué hacer |
|---|---|
| `no such column` | Falta `bin/rails db:migrate` |
| `No route matches` | Revisa `bin/rails routes \| grep nombre` y `config/routes.rb` |
| `undefined method ... for nil` | Una variable no se asignó en el controlador (`@algo`) o el registro no existe |
| El campo nuevo no se guarda | Falta agregarlo al `permit(...)` del controlador |
| `undefined local variable or method` en la vista | Typo, o falta pasarla desde el controlador |
| Migración mal hecha | `bin/rails db:rollback`, corrige el archivo y `bin/rails db:migrate` otra vez |

---

## 7. Plan de práctica para hoy (el mejor uso de tu tiempo)

Trabaja en una rama aparte para no dañar nada:
```bash
git switch -c practica
```
Haz estos ejercicios (los Retos A–I de la sección 6) **escribiendo a mano, sin copiar y pegar de aquí** (el profe te va a ver teclear):

1. (15 min) Reto A: columna `telefono` en `users`, con validación y visible en el listado.
2. (30 min) Reto B: tabla `Brand` con CRUD completo en admin.
3. (15 min) Reto D: cambia el desempate y verifica con `bin/rails console` que cambió el orden.
4. (15 min) Reto C: muestra solo el Top 3 y una card nueva en el ranking.
5. (15 min) Reto F + Reto I: agrega una validación nueva y escríbele su prueba.
6. (20 min) Reto E: requisito nuevo de empresa de punta a punta (migración → modelo → formulario → ranking).
7. (10 min) Lee `monthly_ranking.rb` línea por línea en voz alta; si una línea no la entiendes, pruébala en `bin/rails console`.

Después de practicar: `git switch feat/ranking-general` y no mezcles la rama de práctica.

## 8. Estrategia durante el reto en vivo
- **Repite el pedido con tus palabras** y pregunta si lo entendiste bien antes de teclear.
- **Piensa en voz alta**: "esto necesita migración, modelo, controlador y vista". Mostrar el razonamiento vale casi tanto como el resultado.
- **Haz el cambio mínimo que funcione**, pruébalo, y luego mejóralo.
- **Usa la consola** (`bin/rails console`) para comprobar una consulta antes de ponerla en una vista.
- **Lee el error completo**: Rails dice el archivo y la línea. Los típicos: `no such column` → falta `db:migrate`; `undefined method` → typo o nil; `No route matches` → mira `bin/rails routes`; `ActionController::ParameterMissing`/campo que no guarda → falta en `permit`.
- Si te bloqueas: "déjame ver cómo lo resolví en X" y abre un archivo parecido. Está permitido buscar patrones en tu propio proyecto.

## 9. Pendientes del README antes de entregar
- Línea 54 y 56: faltan el link del video y la URL del despliegue.
- Línea 241: dice `TU NOMBRE COMPLETO`.
