Tạo CSS Sprites với SASS và Compass

# Chuẩn bị project

[Tạo project mới](http://compass-style.org/help/documentation/command-line/) để demo.

Cấu trúc project: 

```
.
├── config.rb
├── images
│   └── sprite
│       ├── about.png
│       ├── about_hov.png
│       ├── blank.png
│       ├── contact_menu.png
│       ├── contact_menu_hov.png
│       ├── design.png
│       ├── design_hov.png
│       ├── order.png
│       └── order_hov.png
├── index.html
├── sass
│   ├── ie.scss
│   ├── print.scss
│   └── screen.scss
└── stylesheets
    ├── ie.css
    ├── print.css
    └── screen.css

```

Source: 

# The easy way

Cách dễ nhất để tạo sprite là sử dụng `Compass's magic import directive`:

Thêm dòng code sau vào cuối file `screen.scss`

```screen.scss 
@import "sprite/*.png";
```
Trỏ để thư mục project và thực hiện lệnh compass compile.

```
cd \path\to\project

compass compile
```

```
.
├── config.rb
├── images
│   ├── sprite
│   │   ├── about.png
│   │   ├── about_hov.png
│   │   ├── blank.png
│   │   ├── contact_menu.png
│   │   ├── contact_menu_hov.png
│   │   ├── design.png
│   │   ├── design_hov.png
│   │   ├── order.png
│   │   └── order_hov.png
│   └── sprite-s4bb045db95.png //file sprite mới được sinh ra 
├── index.html
├── sass
│   ├── ie.scss
│   ├── print.scss
│   └── screen.scss
└── stylesheets
    ├── ie.css
    ├── print.css
    └── screen.css

```

File `sprite-s4bb045db95.png` được sinh ra bằng cách ghép các hình trong thư mục sprite theo thứ tự alphabe. Tên của file được ghép từ tên thư mục chứa các image để tạo sprite và "hash". Hash sẽ thay đổi khi image có thay đổi. Kèm theo việc sinh ra file `sprite-s4bb045db95.png` thì cuối file `screen.css`, css bên dưới cũng được sinh ra.

```screen.css
/* line 112, sprite/*.png */
.sprite-sprite {
  background-image: url('/images/sprite-s4bb045db95.png');
  background-repeat: no-repeat;
}

```

Trong trường hợp bạn muốn có những custom class cho các trường hợp khác nhau thì sử dụng mixin như sau:

@include all-{FOLDER NAME}-sprites;

Trong TH project này thì sẽ thêm mixin như sau:

```sprite.scss
@import "compass/reset";
// sprite
@import "sprite/*.png";
@include all-sprite-sprites;
```

Sẽ sinh ra CSS như bên dưới:

```screen.css
.sprite-sprite, .sprite-about, .sprite-about_hov, .sprite-blank, .sprite-contact_menu, .sprite-contact_menu_hov, .sprite-design, .sprite-design_hov, .sprite-order, .sprite-order_hov {
  background-image: url('/images/sprite-s4bb045db95.png');
  background-repeat: no-repeat;
}
.sprite-about {
  background-position: 0 0;
}
.sprite-about_hov {
  background-position: 0 -9px;
}
.sprite-blank {
  background-position: 0 -18px;
}
.sprite-contact_menu {
  background-position: 0 -28px;
}
.sprite-contact_menu_hov {
  background-position: 0 -42px;
}
.sprite-design {
  background-position: 0 -56px;
}
.sprite-design_hov {
  background-position: 0 -65px;
}
.sprite-order {
  background-position: 0 -74px;
}
.sprite-order_hov {
  background-position: 0 -83px;
}
```

Với mixin `all-{FOLDER NAME}-sprites`, thì Compass sẽ tự động tạo tất cả các class có liên quan. Nếu bạn không muốn Compass tạo tất tần tật như vậy thì Compass có cung cấp các mixin chỉ output CSS cần thiết cho một sprite như sau:

# Controlling class names

```
.about-menu {
  @include sprite-sprite(about);
}
```

Cấu trúc mixin: `@include {SPRITE SHEET NAME}-sprite({SPRITE NAME});`

# Sprite maps

Compass có cung cấp tool `sprite map`,nó cho phép bạn can thiệp sâu hơn việc tạo ra sprite sheets.

Cách viết như sau:

```screen.scss
$menus: sprite-map("sprite/*.png"); /* (Thay cho @import "sprite/*.png";) */

.about-menu {
  background: sprite($menus, about);
}
```

Sẽ sinh ra file `screen.css` như sau:

```screen.css
.about-menu {
  background: url('/images/sprite-sdf894a8bdd.png') 0 0;
}
```
Thử thêm `:hover`

```screen.scss
$menus: sprite-map("sprite/*.png");
.about-menu {
  background: sprite($menus, about);
  &:hover {
      background: sprite($menus, about_hov);
  }
}

```

File css sẽ output như sau:

```screen.css
.about-menu {
  background: url('/images/sprite-sdf894a8bdd.png') 0 0;
}
.about-menu:hover {
  background: url('/images/sprite-sdf894a8bdd.png') 0 -9px;
}
```

# Controlling spacing

Nếu bạn muốn có khoảng cách giữa các sprite trong sprite sheet được sinh ra thì có thể viết theo 2 cách sau:

Using import...

```screen.scss
$sprite-spacing: 5px;
@import "sprite/*.png";
```
Or, if you are using a sprite map...

```screen.scss
$icons: sprite-map("toolbar/*.png", $spacing: 5px);
```

# Controlling layout

Compass supports 4 cách khác nhau để layout sprite sheet:

- vertical
- horizontal
- diagonal
- smart

Để set layout các sprites cho sprite sheeet, ta làm như sau:

Using import...

```screen.scss
$sprite-layout: 'smart';
@import "sprite/*.png";
```

Or, if you are using a sprite map...

```screen.scss
$memus: sprite-map("sprite/*.png", $layout: smart);
```

# Best practice

```screen.scss
$memus: sprite-map("sprite/*.png", $layout: smart);
.about {
	background: sprite($menus, about);
 	&:hover {
 		background: sprite($menus, about_hov);
 	}
}
```

Ở trên, cả `.about` và `&:hover` đều sử dụng lại `background`, đặc biệt là trong thực tế chúng ta sẽ có thêm nhiều properties khác ngoài `background`, nên tốt hơn hết là tạo và sử dụng mixin

```screen.scss
@mixin x-sprite($sprite,$name){
	display: inline-block;
	vertical-align: middle;
	background:sprite($sprite, $name);
}

$menus: sprite-map("sprite/*.png", $layout: smart);
.about {
  @include x-sprite($menus, about);
  &:hover {
    @include x-sprite($menus, about_hov);
  }
}

```

Hy vọng bài viết này đã đủ cung cấp kiến thức cơ bản về sử dụng Compass Sprite cho các bạn. Để sử dụng nâng cao, các bạn có thể sử dụng thêm các sprite util của compass như: `sprite-dimensions` ,`sprite-column` ... 