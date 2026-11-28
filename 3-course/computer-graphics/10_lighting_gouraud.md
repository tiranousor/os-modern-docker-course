# Занятие 10. Освещение 3D-модели: нормали, модель Ламберта и закраска Гуро

## О занятии
В ЛР8 мы создали каркас, в ЛР9 — непрозрачный 3D-объект с Z-буфером. Но все пиксели грани имели одинаковый исходный цвет. Теперь добавим свет. **Z-буфер определяет, какая поверхность видна; освещение определяет её яркость.**

Продолжаем собственный HTML/JavaScript/Canvas-рендерер. WebGL, Three.js и готовое освещение не использовать.

## 1. Векторы и нормаль поверхности
Нормаль — вектор, перпендикулярный грани. Для треугольника A, B, C в координатах камеры:

~~~text
u = B - A
v = C - A
N = normalize(u × v)
~~~

~~~javascript
function sub(a,b) { return {x:a.x-b.x,y:a.y-b.y,z:a.z-b.z}; }
function dot(a,b) { return a.x*b.x+a.y*b.y+a.z*b.z; }
function cross(a,b) {
  return {x:a.y*b.z-a.z*b.y,
          y:a.z*b.x-a.x*b.z,
          z:a.x*b.y-a.y*b.x};
}
function normalize(v) {
  const d = Math.hypot(v.x,v.y,v.z);
  return d < 1e-12 ? null : {x:v.x/d,y:v.y/d,z:v.z/d};
}
function faceNormal(a,b,c) {
  return normalize(cross(sub(b,a),sub(c,a)));
}
~~~

Порядок вершин задаёт ориентацию нормали. При перестановке B и C направление изменится на противоположное. Вырожденные треугольники пропускаем.

## 2. Освещение Ламберта
Пусть N — единичная нормаль, L — единичное направление **от поверхности к источнику**. Тогда:

~~~text
diffuse = max(0, N · L)
intensity = clamp(ambient + strength * diffuse, 0, 1)
~~~

~~~javascript
function lambert(n,l,ambient=0.15,strength=0.85) {
  const nn=normalize(n), ll=normalize(l);
  if (!nn || !ll) return ambient;
  return Math.max(0,Math.min(1,ambient+strength*Math.max(0,dot(nn,ll))));
}
function shadeColor(rgb,intensity) {
  return rgb.map(v=>Math.round(Math.max(0,Math.min(255,v*intensity))));
}
~~~

Для базового цвета [200,120,80] и интенсивности 0.5 получится [100,60,40]. Это учебная модель, без физически корректной обработки цветового пространства.

## 3. Плоская закраска (Flat Shading)
Одна нормаль на треугольник, одна интенсивность, постоянный цвет всех его пикселей:

~~~javascript
const n = faceNormal(a3,b3,c3);
if (n) {
  const brightness = lambert(n,lightDirection,ambient,strength);
  const color = shadeColor(baseColor,brightness);
  rasterTriangle(a2,b2,c2,color,image,depth,perspective);
}
~~~

Здесь a3,b3,c3 — точки в координатах камеры, a2,b2,c2 — экранные точки с сохранённой глубиной z из ЛР9. Плоская квадратная грань, разбитая на два согласованно ориентированных треугольника, должна иметь одинаковый цвет.

## 4. Закраска Гуро (Gouraud Shading)
Теперь освещение рассчитывается в каждой вершине: IA, IB, IC. Цвет пикселя зависит от интерполяции этих значений.

Нормали вершин можно получить усреднением нормалей соседних треугольников:

~~~javascript
function averagedNormals(vertices,triangles) {
  const sums=vertices.map(()=>({x:0,y:0,z:0}));
  for (const [ia,ib,ic] of triangles) {
    const n=cross(sub(vertices[ib],vertices[ia]),
                  sub(vertices[ic],vertices[ia]));
    for (const id of [ia,ib,ic]) {
      sums[id].x+=n.x; sums[id].y+=n.y; sums[id].z+=n.z;
    }
  }
  return sums.map(normalize);
}
~~~

Здесь используется усреднение с весом площади. Для куба безусловное усреднение общих вершин **сгладит острые рёбра**, поэтому предусмотрите два режима: жёсткие грани (разные нормали вершин на разных гранях) и сглаженные вершины.

## 5. Барицентрическая интерполяция
Используем функцию barycentric() из ЛР9, которая возвращает wa, wb, wc для экранного пикселя.

В ортографической проекции:

~~~text
I = wa*IA + wb*IB + wc*IC
~~~

В перспективной проекции нужна коррекция по глубине:

~~~text
I = (wa*IA/zA + wb*IB/zB + wc*IC/zC) /
    (wa/zA + wb/zB + wc/zC)
~~~

~~~javascript
function intensityAt(w,a,b,c,perspective) {
  if (!perspective)
    return w.wa*a.intensity+w.wb*b.intensity+w.wc*c.intensity;
  const den=w.wa/a.z+w.wb/b.z+w.wc/c.z;
  if (den<=0) return null;
  return (w.wa*a.intensity/a.z+
          w.wb*b.intensity/b.z+
          w.wc*c.intensity/c.z)/den;
}
~~~

a,b,c — проецированные вершины, но они **сохраняют исходную глубину и рассчитанную интенсивность**.

## 6. Совместное использование с Z-буфером
Внутри пиксельного цикла rasterTriangle():
~~~javascript
const weights=barycentric(a,b,c,{x:x+0.5,y:y+0.5});
if (!weights) return;
if (weights.wa < -1e-9 || weights.wb < -1e-9 || weights.wc < -1e-9) continue;

const z=depthAt(weights,a,b,c,perspective);
const i=y*width+x;
if (Number.isFinite(z) && z>0 && z<depth[i]) {
  const brightness=intensityAt(weights,a,b,c,perspective);
  if (brightness===null) continue;
  depth[i]=z;
  putPixel(image.data,width,x,y,shadeColor(baseColor,brightness));
}
~~~

В режиме Flat Shading вместо intensityAt() берите постоянный цвет грани. Z-буфер в обоих режимах одинаков.

## 7. Отсечение ближней плоскости
В ЛР9 мы отсекали треугольник при z < near. Теперь вершины хранят ещё intensity или нормаль. При создании новой вершины пересечения нужно **тем же коэффициентом t интерполировать атрибут**:

~~~javascript
function cutNearWithIntensity(a,b,near) {
  const t=(near-a.z)/(b.z-a.z);
  return {x:a.x+t*(b.x-a.x),
          y:a.y+t*(b.y-a.y),
          z:near,
          intensity:a.intensity+t*(b.intensity-a.intensity)};
}
~~~

Отсечение выполняется в координатах камеры до перспективной проекции.

## 8. Направленный и точечный свет
Основной вариант — направленный источник: L одинаков для всех точек в координатах камеры. Вектор источника не должен случайно вращаться вместе с объектом. Дополнительно можно реализовать точечный свет в позиции S: для вершины P направление L = normalize(S - P). Тени, зеркальные блики и трассировка лучей не требуются.

## 9. Проверки
1. При ambient=1, strength=0 все грани получают базовый цвет.
2. N и L совпадают: диффузная часть равна 1.
3. N и L перпендикулярны: диффузная часть равна 0.
4. N противоположна L: диффузная часть равна 0.
5. Поворот куба меняет яркость при фиксированном свете.
6. Flat/Gouraud визуально различаются на модели со сглаженными нормалями.
7. Жёсткие нормали сохраняют грани куба визуально плоскими.
8. В перспективе intensity интерполируется с поправкой 1/z.
9. Z-буфер корректен в обоих режимах.
10. Отсечение near не даёт NaN или разрывов.

---

# Практическая работа №10. Освещение: Flat и Gouraud

Создайте папку computer-graphics/10/. **Продолжите проект ЛР9**, сохранив каркас, проекции и программный Z-буфер.

1. Реализуйте собственные sub(), dot(), cross(), normalize(), faceNormal().
2. Добавьте направленный источник, настраиваемые ambient, strength и направление света.
3. Реализуйте Flat Shading по одной нормали на треугольник.
4. Реализуйте Gouraud Shading по нормалям вершин и барицентрической интерполяции. В перспективе обязательно используйте коррекцию 1/z.
5. Добавьте переключатели Flat/Gouraud и жёстких/сглаженных нормалей.
6. Сохраните корректное near-отсечение с интерполяцией атрибутов вершин.
7. Покажите в интерфейсе нормаль одной грани, N·L, интенсивность и RGB; выполните все 10 проверок.

## Что сдавать
~~~text
computer-graphics/10/
  index.html
  style.css
  app.js
  README.md
~~~

В README: формулы, объяснение нормалей, ручной расчёт N·L и интенсивности, пример интерполяции в пикселе, скриншоты Flat/Gouraud, таблица тестов и объяснение поведения куба при сглаживании.

**Не засчитывается:** готовое освещение Three.js/WebGL, случайное затемнение граней без нормалей или отказ от собственного Z-буфера.
