# Tecalis Landing Page - Responsive Design

## 📋 Descripción

Landing page responsive desarrollada con HTML5, CSS3 y JavaScript vanilla. Diseñada para ser **Pixel Perfect** y completamente responsive en todos los dispositivos (Mobile, Tablet y Desktop).

## ✨ Características

### 🎨 Diseño
- **Pixel Perfect**: Implementación exacta del diseño proporcionado
- **Responsive Design**: Adaptable a Mobile (≤480px), Tablet (481px-768px) y Desktop (≥769px)
- **Modern UI**: Interfaz limpia y moderna con animaciones sutiles
- **Accessibility**: Cumple con estándares de accesibilidad WCAG 2.1

### 📱 Responsive Breakpoints
- **Mobile**: ≤ 480px
- **Tablet**: 481px - 768px  
- **Desktop**: 769px - 1023px
- **Large Desktop**: ≥ 1024px

### 🚀 Funcionalidades
- **Interactive Cards**: Tarjetas expandibles con animaciones
- **Keyboard Navigation**: Navegación completa por teclado
- **Smooth Animations**: Transiciones suaves y optimizadas
- **Performance Optimized**: Carga rápida y eficiente

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica y accesible
- **CSS3**: 
  - CSS Custom Properties (Variables)
  - Flexbox y Grid
  - Media Queries
  - Animaciones y transiciones
- **JavaScript ES6+**: 
  - Vanilla JavaScript
  - Intersection Observer API
  - Event handling

## 📁 Estructura del Proyecto

```
prueba_Tecalis_Andreina/
├── assets/
│   ├── fonts/          # Fuentes Montserrat
│   └── images/         # Imágenes SVG
│       ├── chape.svg
│       ├── logo.svg
│       ├── mobile.svg
│       └── ordenador.svg
├── Index.html          # Archivo principal
├── style.css           # Estilos CSS
└── README.md           # Documentación
```

## 🎯 Características Técnicas

### CSS Architecture
- **CSS Variables**: Sistema de variables para colores, espaciados y breakpoints
- **Mobile First**: Enfoque mobile-first para responsive design
- **BEM Methodology**: Estructura de clases organizada
- **Performance**: CSS optimizado y minificado

### JavaScript Features
- **Modular Code**: Código organizado y reutilizable
- **Event Handling**: Manejo de eventos click y keyboard
- **Accessibility**: Soporte completo para lectores de pantalla
- **Animation Control**: Control preciso de animaciones

## 🚀 Instalación y Uso

### Requisitos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- Servidor web local (opcional, para desarrollo)

### Instalación
1. Clona o descarga el repositorio
2. Abre `Index.html` en tu navegador
3. ¡Listo para usar!

### Desarrollo Local
```bash
# Si tienes Python instalado
python -m http.server 8000

# Si tienes Node.js instalado
npx serve .

# Si tienes PHP instalado
php -S localhost:8000
```

## 📱 Responsive Design

### Mobile (≤480px)
- Layout vertical optimizado
- Botones y elementos táctiles
- Imágenes adaptadas al tamaño de pantalla
- Navegación simplificada

### Tablet (481px-768px)
- Layout intermedio
- Elementos redimensionados
- Mejor aprovechamiento del espacio

### Desktop (≥769px)
- Layout horizontal completo
- Sección desktop específica
- Imagen de ordenador en el lado izquierdo
- Tarjetas estáticas sin animaciones

## 🎨 Sistema de Diseño

### Colores
```css
--primary-color: #2c3e50
--accent-color: #3498db
--accent-light: #46D6DD
--accent-bg: #DDFFFF
--text-color: #333
--text-light: #666
```

### Tipografía
- **Font Family**: Montserrat
- **Weights**: 400, 500, 600, 700
- **Sizes**: 16px, 18px, 36px (responsive)

### Espaciados
```css
--spacing-xs: 0.5rem
--spacing-sm: 1rem
--spacing-md: 1.5rem
--spacing-lg: 2rem
--spacing-xl: 3rem
--spacing-xxl: 4rem
```

## ♿ Accesibilidad

### Características Implementadas
- **Semantic HTML**: Uso correcto de etiquetas semánticas
- **ARIA Labels**: Etiquetas descriptivas para elementos interactivos
- **Keyboard Navigation**: Navegación completa por teclado
- **Focus Management**: Gestión adecuada del foco
- **Screen Reader Support**: Compatible con lectores de pantalla

### Navegación por Teclado
- **Tab**: Navegación entre elementos interactivos
- **Enter/Space**: Activación de botones y tarjetas
- **Escape**: Cerrar elementos expandidos

## 🔧 Personalización

### Modificar Colores
Edita las variables CSS en `:root`:
```css
:root {
    --primary-color: #tu-color;
    --accent-color: #tu-accent;
    /* ... */
}
```

### Cambiar Breakpoints
Modifica las variables de breakpoints:
```css
:root {
    --mobile: 480px;
    --tablet: 768px;
    --desktop: 1024px;
    --large-desktop: 1200px;
}
```

### Agregar Nuevas Secciones
1. Añade el HTML en `Index.html`
2. Crea los estilos correspondientes en `style.css`
3. Asegúrate de que sea responsive

## 📊 Performance

### Optimizaciones Implementadas
- **CSS Variables**: Reducción de código repetido
- **Efficient Selectors**: Selectores CSS optimizados
- **Minimal JavaScript**: JavaScript ligero y eficiente
- **Optimized Images**: Imágenes SVG para escalabilidad
- **Font Loading**: Precarga de fuentes críticas

### Métricas Objetivo
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1
- **First Input Delay**: < 100ms

## 🧪 Testing

### Navegadores Soportados
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

### Dispositivos Testeados
- ✅ iPhone SE (375px)
- ✅ iPhone 12 (390px)
- ✅ iPad (768px)
- ✅ Desktop (1920px)
- ✅ Large Desktop (2560px)

## 📝 Changelog

### v1.0.0 (2024-01-XX)
- ✨ Implementación inicial
- 📱 Responsive design completo
- ♿ Accesibilidad implementada
- 🎨 Pixel perfect design
- 🚀 Performance optimizada

## 🤝 Contribución

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**Andreina** - *Desarrollo Frontend*

## 📞 Contacto

- **Email**: [l.andreina14@gmail.com]

---

⭐ Si este proyecto te ha sido útil, ¡dale una estrella!
