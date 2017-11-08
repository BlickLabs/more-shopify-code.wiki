# Create custom carousels with SlickJS.


To create custom carousel as shown in the image, you have to add the full version of [slickJS](http://kenwheeler.github.io/slick/), since the one that Shopify works with does not work. The version with which we work in this **slickjs** example is the **1.8.0**.

**Preview**

![Carousel Shopify](https://preview.ibb.co/kZwHDG/c7646274_77f6_4f21_8801_37ef9cb30bec_png_embedded_og.png)

**Demo**

[Carousel Custom](https://braunkermx.myshopify.com)

***

### Add SlickJS

Inside the shopify themes editor go to the **Assets** folder and **add a new asset**, you can upload the file.js or create a file with the extension .js and copy the coding inside.

### Add slickJS in theme.liquid

Once added the slickjs code to our assets, at the time of adding it to the header of our **theme.liquid** to be able to use it.

In the **theme.liquid** file, before the closing tag `</head>` the following is added:

```JS
<!--[if (gt IE 9)|!(IE)]><!--><script src="{{ 'file.js' | asset_url }}" defer="defer"></script><!--<![endif]-->
<!--[if lte IE 9]><script src="{{ 'file.js' | asset_url }}"></script><![endif]-->
```

> Where **file.js** is the name of the file that was uploaded or created previously.

### Use in a section or template

> How to use SlickJS can [read the documentation](http://kenwheeler.github.io/slick/).

If the carousel is going to be used **_inside a section_** it must go between the tags:

```JS
{% javascript %}
  // Code JS...
{% endjavascript %}
```

And within a _**template**_:

```JS
<script>
  // Code JS...
</script>

```

Example of configuration code of the demo carousel:

```JS
{% javascript %}

$('.logo-bar_carroussel').slick({
  nextArrow: '<button type="button" class="slick-next fa fa-chevron-right">Next</button>',
  prevArrow: '<button type="button" class="slick-prev fa fa-chevron-left">Prev</button>',
  dots: true,
  infinite: true,
  slidesToShow: 4,
  slidesToScroll: 4,
  responsive: [
    {
      breakpoint: 1024,
      settings: {
        slidesToShow: 3,
        slidesToScroll: 3,
        infinite: true,
        dots: true
      }
    },
    {
      breakpoint: 600,
      settings: {
        slidesToShow: 2,
        slidesToScroll: 2
      }
    },
    {
      breakpoint: 480,
      settings: {
        dots: false,
        slidesToShow: 1,
        slidesToScroll: 1
      }
    }
  ]
});
  
{% endjavascript %}
```
### Finally

Complete code of the example shown in the preliminary image.

```JS
{% javascript %}

$('.logo-bar_carroussel').slick({
  nextArrow: '<button type="button" class="slick-next fa fa-chevron-right">Next</button>',
  prevArrow: '<button type="button" class="slick-prev fa fa-chevron-left">Prev</button>',
  dots: true,
  infinite: true,
  slidesToShow: 4,
  slidesToScroll: 4,
  responsive: [
    {
      breakpoint: 1024,
      settings: {
        slidesToShow: 3,
        slidesToScroll: 3,
        infinite: true,
        dots: true
      }
    },
    {
      breakpoint: 600,
      settings: {
        slidesToShow: 2,
        slidesToScroll: 2
      }
    },
    {
      breakpoint: 480,
      settings: {
        dots: false,
        slidesToShow: 1,
        slidesToScroll: 1
      }
    }
  ]
});
  
{% endjavascript %}

<div id="braunker-more-LogosSlider" class="braunker-more__Container_Carousel">
  {% if section.settings.title != blank %}
    <div class="section-header text-center">
      <h2>{{ section.settings.title | escape }}</h2>
    </div>
  {% endif %}

  <div class="logo-bar_carroussel">
    {% for block in section.blocks %}
    	{{ foorloop.index }}
        <div class="logo-bar__item carroussel-item-{{ forloop.index }} {% if section.settings.title_enable %} logo-bar__item--large{% endif %}" {{ block.shopify_attributes }}>
          {% if block.settings.link != blank %}
            <a href="{{ block.settings.link }}" class="logo-bar__link">
          {% endif %}
          {% if block.settings.image != blank %}
            {{ block.settings.image | img_url: '160x160', scale: 2 | img_tag: section.settings.image.alt, 'logo-bar__image' }}
          {% else %}
            {{ 'logo' | placeholder_svg_tag: 'placeholder-svg' }}
          {% endif %}
          {% if block.settings.link != blank %}
            </a>
          {% endif %}
        </div>
      {% endfor %}
  </div>
</div>
  {% if section.blocks.size == 0 %}
    {% include 'no-blocks' %}
  {% endif %}

{% schema %}
  {
    "name": "Braunker LogosSlider",
    "class": "index-section",
    "max_blocks": 20,
    "settings": [
      {
        "type": "text",
        "id": "title",
        "label": "Heading",
        "default": "Logo list"
      }
    ],
    "blocks": [
      {
        "type": "logo_image",
        "name": "Logo",
        "settings": [
          {
            "type": "image_picker",
            "id": "image",
            "label": "Image"
          },
          {
            "type": "url",
            "id": "link",
            "label": "Link",
            "info": "Optional"
          }
        ]
      }
    ],
    "presets": [
      {
        "name": "Braunker LogosSlider",
        "category": "Image",
        "blocks": [
          {
            "type": "logo_image"
          },
          {
            "type": "logo_image"
          },
          {
            "type": "logo_image"
          },
          {
            "type": "logo_image"
          }
        ]
      }
    ]
  }
{% endschema %}

```

Any questions ask our guru @Enrique199413  :simple_smile:


***


# Remove slick height of debut template (remember only in mobile)

```CSS
.slideshow.slideshow--medium {
    height: 500px;
}
```