**4. `Responsive-Tasarim.md`
** ```markdown 
# Responsive Tasarım 
Responsive tasarım, bir web sitesinin masaüstü, tablet ve telefon ekranlarında bozulmadan, okunabilir ve kullanışlı görünmesini sağlayan yaklaşımdır. Genellikle `@media` sorguları ve esnek ölçüler (`%`, `rem`, `vw`) kullanılır.

## İlgili Notlar 
- Esnek kutular için [[Flexbox]] ve [[CSS-Grid]] 
- Arama motoru sıralamasını etkilediği için [[SEO]]
- Yaşanılan bir taşma sorunu için [[Hata-Cozumleri]] 

- ## Kısa Örnek
```css 
@media (max-width: 768px) { .galeri { grid-template-columns: 1fr; } }


 #css #tasarim #web-tasarim 