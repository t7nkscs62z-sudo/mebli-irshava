// products data
const PRODUCTS = [
  {
    id: "1",
    title: "Диван 'Irsha Lux'",
    price: "12 500 грн",
    short: "Комфортний тримісний диван у сучасному стилі.",
    desc: "Широкий диван із м\'якою оббивкою, каркас з натурального дерева. Розміри: 220x95x85 см.",
    img: "https://via.placeholder.com/1200x800?text=Divan+Irsha+Lux"
  },
  {
    id: "2",
    title: "Шафа 'Classic 3D'",
    price: "8 200 грн",
    short: "Трикамерна шафа з дзеркалами.",
    desc: "Міцна шафа з великим простором для зберігання. Матеріал — ДСП, покриття меламін.",
    img: "https://via.placeholder.com/1200x800?text=Shafa+Classic+3D"
  },
  {
    id: "3",
    title: "Стіл 'Oak Solid'",
    price: "5 400 грн",
    short: "Обідній стіл із натурального дуба.",
    desc: "Ручна обробка, довговічна поверхня, розміри 160x90 см.",
    img: "https://via.placeholder.com/1200x800?text=Stil+Oak+Solid"
  },
  {
    id: "4",
    title: "Крісло 'Comfort Pro'",
    price: "3 100 грн",
    short: "Ергономічне крісло для відпочинку.",
    desc: "М\'яке крісло з підголівником і підлокітниками. Ідеально для вітальні.",
    img: "https://via.placeholder.com/1200x800?text=Krislo+Comfort+Pro"
  },
  {
    id: "5",
    title: "Тумба 'Minimal'",
    price: "1 900 грн",
    short: "Компактна тумбочка під телевізор.",
    desc: "Сучасний дизайн, місце під медіапристрої, розміри 120x40x45 см.",
    img: "https://via.placeholder.com/1200x800?text=Tumba+Minimal"
  },
  {
    id: "6",
    title: "Кухонний гарнітур 'Elegance'",
    price: "25 000 грн",
    short: "Комплект для кухні 3 метри.",
    desc: "Гарантія 2 роки, фасади з ламінату, можливість замовлення у різних кольорах.",
    img: "https://via.placeholder.com/1200x800?text=Kuh+Elegance"
  },
  {
    id: "7",
    title: "Ліжко 'Comfort Sleep'",
    price: "9 800 грн",
    short: "Двоспальне ліжко з ортопедичною основою.",
    desc: "Вбудовані шухляди для білизни, розміри 180x200 см.",
    img: "https://via.placeholder.com/1200x800?text=Lizhko+Comfort+Sleep"
  },
  {
    id: "8",
    title: "Стілець 'Loft'",
    price: "750 грн",
    short: "Металевий стілець у лофт стилі.",
    desc: "Міцний та легкий, ідеальний для кафе та кухні.",
    img: "https://via.placeholder.com/1200x800?text=Stilets+Loft"
  }
];

// render a grid of products into an element id
function renderProductsGrid(elId) {
  const container = document.getElementById(elId);
  if (!container) return;
  container.innerHTML = "";
  PRODUCTS.forEach(p => {
    const card = document.createElement("article");
    card.className = "card";
    card.innerHTML = `
      <img src="${p.img}" alt="${p.title}" />
      <h3>${p.title}</h3>
      <p class="muted">${p.short}</p>
      <div class="price">${p.price}</div>
      <div class="actions">
        <a class="btn" href="product.html?id=${p.id}">Дізнатися більше</a>
      </div>
    `;
    container.appendChild(card);
  });
}

// render featured - use first 3
function renderFeatured() {
  const el = document.getElementById('featured-grid');
  if (!el) return;
  PRODUCTS.slice(0,3).forEach(p => {
    const card = document.createElement("article");
    card.className = "card";
    card.innerHTML = `
      <img src="${p.img}" alt="${p.title}" />
      <h3>${p.title}</h3>
      <p class="muted">${p.short}</p>
      <div class="price">${p.price}</div>
      <div class="actions">
        <a class="btn" href="product.html?id=${p.id}">Дізнатися більше</a>
      </div>
    `;
    el.appendChild(card);
  });
}

// render product page by id into #product-container
function renderProductPage(id) {
  const p = PRODUCTS.find(x => x.id === id);
  const container = document.getElementById('product-container');
  if (!container) return;
  if (!p) {
    container.innerHTML = "<p>Товар не знайдено.</p>";
    return;
  }
  container.innerHTML = `
    <div class="product">
      <div>
        <img src="${p.img}" alt="${p.title}">
      </div>
      <aside class="specs">
        <h1>${p.title}</h1>
        <p class="muted">${p.desc}</p>
        <p class="price" style="font-size:1.25rem;margin-top:10px">${p.price}</p>
        <div style="margin-top:12px">
          <a class="btn" href="tel:+380966674010">Замовити: +380 (96) 667 4010</a>
        </div>
        <div style="margin-top:10px">
          <a class="btn" href="contacts.html">Інші контакти</a>
        </div>
      </aside>
    </div>
  `;
}

// auto-run on pages where needed
document.addEventListener('DOMContentLoaded', function(){
  renderProductsGrid('products-grid'); // catalog page
  renderFeatured(); // index page
});
