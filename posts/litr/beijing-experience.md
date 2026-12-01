---
title: Beijing Experience
date: 2026-11-26
category: litr
tags:
  - beijing
genre: waypoint
status: tbc
---

北京游历指南。

<!-- more -->

<style>
#md section:has(> h2) {
  display: grid;
  grid-template-columns: minmax(20ch, auto) 1fr;
  gap: 1rem;

  > *, > section > * {
    grid-column: 1 / -1;
    margin: 0;
  }

  > h2 {
    margin-top: 1.5rem;
  }

  h3 {
    margin-top: 0.5rem;
  }

  section:has(> h3) {
    display: contents;
  }

  section:has(> h4) {
    margin: 0;
  }
}

#md section:has(> h4) {
  display: grid;
  grid-template-columns: subgrid;
  justify-items: start;
  gap: 0.5rem;

  > * {
    margin: 0;
  }

  > h4 {
    grid-column: 1;
    font-size: 1rem;
    line-height: unset;
  }

  > :not(h4) {
    grid-column: 2;
  }
}

[aria-current="true"] {
  color: var(--color-one-front);
}

[aria-selected="true"] {
  color: var(--color-two-front);
}
</style>

<script>
document.addEventListener("waypoint:select", (event) => {
  const { data, targetElement } = event.detail;
  if (targetElement) {
    targetElement.ariaCurrent = "true";
    document.querySelectorAll(`#${targetElement.id} ~ details`).forEach((el) => {
      el.open = true;
    });
    document.querySelectorAll("[aria-current]").forEach((el) => {
      if (el !== targetElement) {
        el.removeAttribute("aria-current");
      }
    });
  }
});

document.addEventListener("waypoint:focus", (event) => {
  const { data, targetElement } = event.detail;
  if (targetElement) {
    targetElement.ariaSelected = "true";
    document.querySelectorAll("[aria-selected]").forEach((el) => {
      if (el !== targetElement) {
        el.removeAttribute("aria-selected");
      }
    });
  }
});

document.addEventListener("waypoint:unfocus", (event) => {
  const { data, targetElement } = event.detail;
  if (targetElement) {
    targetElement.removeAttribute("aria-selected");
  }
});
</script>

<component is="medialinks">
title: 北京北京
artist: 汪峰
album: 勇敢的心
albumArt: https://y.qq.com/music/photo_new/T002R300x300M000004CFwog26ax08_1.jpg
links:
  qq: https://y.qq.com/n/ryqq_v2/songDetail/001fkWNw2eaEYT
  netease: https://music.163.com/#/song?id=155908
  bilibili: https://www.bilibili.com/video/BV1bipweiEMf/?vd_source=7cca6d674778ff4ec56b3d81fbdf709e
  youtube: https://www.youtube.com/watch?v=tFrlQqjwYvk&list=RDtFrlQqjwYvk
</component>

> 我在这里欢笑　我在这里哭泣  
> 我在这里活着　也在这儿死去  
> 我在这里祈祷　我在这里迷惘  
> 我在这里寻找　在这里失去

## 吃

### ~~老字号~~


#### 麦当劳

```yaml
lat: 39.9808855
lng: 116.3010057
```

:::details[麦门]
> 麦当劳（海淀镇餐厅），海淀区海淀大街甲 36 号  
> [高德](https://ditu.amap.com/ssr/place/B000A8405T) [百度](https://map.baidu.com/poi/%E9%BA%A6%E5%BD%93%E5%8A%B3(%E6%B5%B7%E6%B7%80%E5%BA%97)/@12948087.985000914,4836521.460000001,19z?uid=7e2640b31554872708ccddff&querytype=detailConInfo)

地址所示为*全世界倒数第二差*的麦当劳。我就喜欢。
:::

#### 肯德基

```yaml
lat: 39.9861653
lng: 116.2988799
```

:::details[肯德基家乡鸡]
> 肯德基（硅谷科技大厦餐厅），海淀区草场 1 号  
> [高德](https://ditu.amap.com/ssr/place/B0IATCUFXH) [百度](https://map.baidu.com/poi/%E8%82%AF%E5%BE%B7%E5%9F%BA(%E7%A1%85%E8%B0%B7%E7%A7%91%E6%8A%80%E5%A4%A7%E5%8E%A6%E5%BA%97)/@12947905.849090287,4837314.228610914,21z?uid=14cdc85e45b08a8e0e0e6bb4&querytype=detailConInfo)


地址所示为全世界第二好的肯德基，人称「[肯教](https://www.openstreetmap.org/node/1162973533)」。第一好的据说在东源大厦。
:::

### 小吃与早点

#### 北京稻香村

```yaml
lat: 39.9341947
lng: 116.4109862
```

:::details[糕点熟食连锁店]
南货糕点铺。*只有招牌中带北京二字，有三禾标志，行书字体*。否则是人称「苏稻」的苏州稻香村——极为难吃。

地图上的地址是第一营业部，东城区东四北大街 126 号。可以就近选择。零号店比较特殊，有一些[创新](-昂贵)产品。

- 牛舌饼、枣花酥、紫菜蛋糕、金猪饼，还有名不副实的香芋酥、抹茶酥是本人的最爱。枣泥方糕、金桔酥和山楂锅盔应该也不错。牛舌饼有木糖醇版本。
- 其他小吃，如果喜甜的话，推荐蜜三刀和糖耳朵。开口笑没有那么甜，好像也被称作开花枣，虽然本人从来没这么叫过。
- 熟食区的松仁小肚和蒜肠是祖父逢年过节一定会买的。长条状有虎皮的肉庚不知是否还有卖。
- 纯血江浙沪人可以购买素什锦，分为四样和八样两种。
:::

#### 护国寺小吃

```yaml
lat: 39.9336085
lng: 116.3684550
```

:::details[奶油炸糕及清真小吃]
> 护国寺小吃（护国寺西巷店），总店，西城区护国寺大街 93 号  
> [高德](https://ditu.amap.com/ssr/place/B000A7YYPF) [百度](https://map.baidu.com/poi/%E6%8A%A4%E5%9B%BD%E5%AF%BA%E5%B0%8F%E5%90%83(%E6%8A%A4%E5%9B%BD%E5%AF%BA%E6%80%BB%E5%BA%97)/@12955647.185,4829743.5,19z?uid=fc76752433f4e3e34e776e3c&querytype=detailConInfo)

奶油炸糕是其他小吃店吃不到的满族美食，质感类似泡芙，趁热蘸白砂糖吃。炸糕也不错，和东北的炸糕很像。

他家面茶还可以。豆汁有些寡淡。
:::

#### 增胜魁小吃店

```yaml
lat: 39.926226
lng: 116.404623
```

:::details[糖油饼]
> 东城区大佛寺东街 26 号  
> [高德](https://ditu.amap.com/ssr/place/B000AA1A79) [百度](https://map.baidu.com/poi/%E5%A2%9E%E7%9B%9B%E9%AD%81%E5%B0%8F%E5%90%83%E5%BA%97/@12959644.6526779,4828458.894614857,20.48z?uid=7388dffd491c72f2d2ff23f8&querytype=detailConInfo)

糖油饼。便宜、扎实。
:::

#### 白记年糕

```yaml
lat: 39.8856789
lng: 116.3571013
```

:::details[元宵]
> 西城区牛街 5 号  
> [高德](https://ditu.amap.com/ssr/place/B000A7Q2CB) [百度](https://map.baidu.com/poi/%E6%B8%85%E7%9C%9F%E7%99%BD%E8%AE%B0%E5%B9%B4%E7%B3%95(%E7%89%9B%E8%A1%97%E5%8C%97%E5%8F%A3%E5%BA%97)/@12954373.544647554,4822705.909192013,21z?uid=44a644c1958624b3aeb22a89)

牛街清真超市里的小档口。除了年糕，为了他家的元宵——不是汤圆——在寒风中大排长龙。
:::

#### 宝记豆汁

```yaml
lat: 39.885206
lng: 116.357953
```

:::details[炒草莓]
> 西城区输入胡同 27 号  
> [高德](https://ditu.amap.com/ssr/place/B000A10E2D) [百度](https://map.baidu.com/poi/%E6%B8%85%E7%9C%9F%E7%89%9B%E8%A1%97%E5%AE%9D%E8%AE%B0%E8%B1%86%E6%B1%81%E5%BA%97(%E7%89%9B%E8%A1%97%E8%BE%93%E5%85%A5%E8%83%A1%E5%90%8C%E5%BA%97)/@12954489.059093049,4822667.087270413,21z?uid=d6ee8724d4a0a0f9a9f0cd86&querytype=detailConInfo)

他家的豆汁没尝试过，但深冬时节的炒草莓是别处没见到的。炒红果在山楂的季节理应也不错。
:::

#### 老磁器口豆汁店

```yaml
lat: 39.886967
lng: 116.399927
```

:::details[豆汁]
> 东城区天坛北里 5 号楼  
> [高德](https://ditu.amap.com/ssr/place/B0FFKNN07P) [百度](https://map.baidu.com/poi/%E8%80%81%E7%A3%81%E5%99%A8%E5%8F%A3%E8%B1%86%E6%B1%81%E5%BA%97(%E5%A4%A9%E5%9D%9B%E5%BA%97)/@12959071.07430487,4823008.52721201,20.26z?uid=cb4fd14645e1cb589d9d6852&querytype=detailConInfo)

比较正宗的豆汁。请配焦圈和咸菜丝。
:::

### 简餐

#### 门框胡同百年卤煮

```yaml
lat: 39.9390558
lng: 116.3627113
```

:::details[卤煮火烧]
> 门框胡同百年卤煮（新街口店），赵登禹路 2 号  
> [高德](https://ditu.amap.com/ssr/place/B000A9JOL6) [百度](https://map.baidu.com/poi/%E9%97%A8%E6%A1%86%E8%83%A1%E5%90%8C%E7%99%BE%E5%B9%B4%E5%8D%A4%E7%85%AE(%E6%96%B0%E8%A1%97%E5%8F%A3%E5%BA%97)/@12954985.055,4830502.819999999,19z?uid=25b36eed7b5e2b14abf0cd64&querytype=detailConInfo)

最受欢迎的门框胡同卤煮分店。常点小肠卤煮，一份炸灌肠，再来一瓶北冰洋。
:::

#### 新川面馆

```yaml
lat: 39.938676
lng: 116.366740
```

:::details[麻酱凉面]
> 西城区新街口南大街 14 号  
> [高德](https://ditu.amap.com/ssr/place/B000A7CVCE) [百度](https://map.baidu.com/poi/%E6%96%B0%E5%B7%9D%E9%9D%A2%E9%A6%86(%E6%96%B0%E8%A1%97%E5%8F%A3%E8%B5%B7%E6%BA%90%E5%BA%97)/@12955425.56,4830425.48,21z?uid=8d96925c6cdc855cc1f1cf25&querytype=detailConInfo)

麻酱凉面。顶级的麻酱调配，有醋、糖和一点点芥末，搭配黄瓜码。甜辣黄瓜和圆白菜两道小凉菜都爽口，虽然显然不辣。店面非常小。要是没开荤不过瘾，南边紧挨着的老西安饭庄的羊肉串不错。
:::

#### 杏园餐厅

```yaml
lat: 39.930091
lng: 116.367142
```

:::details[炖肉面和北京家常菜]
> 杏园餐厅（平安里店），西城区西四北大街 24 号  
> [高德](https://ditu.amap.com/ssr/place/B000A7C41S) [百度](https://map.baidu.com/poi/%E6%9D%8F%E5%9B%AD%E9%A4%90%E5%8E%85(%E8%A5%BF%E5%9B%9B%E5%8C%97%E5%A4%A7%E8%A1%97%E5%BA%97)/@12955639.685,4829346,19z?uid=5e53af1aabf5c7464151c01e&querytype=detailConInfo)

炖肉面。五花肉比较肥，一抿就化的软烂程度。看起来糖醋里脊和软炸虾人都是很好的。
:::

#### 故乡酒家

```yaml
lat: 39.928691
lng: 116.366823
```

:::details[延吉冷面]
> 西城区西四北大街 59 号  
> [高德](https://ditu.amap.com/ssr/place/B000A4B4E8) [百度](https://map.baidu.com/poi/%E5%BB%B6%E5%90%89%E5%86%B7%E9%9D%A2%E6%95%85%E4%B9%A1%E9%85%92%E5%AE%B6(%E5%B9%B3%E5%AE%89%E9%87%8C%E5%BA%97)/@12955610.185,4829163,19z?uid=4daf9eaa2de5667c077ce82f&querytype=detailConInfo)

延吉式朝鲜冷面。略贵，本人心目中超过华天的延吉冷面。搭配辣牛肉吃比较奢侈。
:::

#### 方砖厂 69 号炸酱面

```yaml
lat: 39.9367815
lng: 116.3935981
```

:::details[炸酱面]
> 方砖厂 69 号炸酱面总店，东城区方砖厂胡同 1 号  
> [高德](https://ditu.amap.com/ssr/place/B0FFHOVAWI) [百度](https://map.baidu.com/poi/%E6%96%B9%E7%A0%96%E5%8E%8269%E5%8F%B7%E7%82%B8%E9%85%B1%E9%9D%A2(%E6%96%B9%E7%A0%96%E5%8E%82%E8%83%A1%E5%90%8C%E5%BA%97)/@12958386.381518375,4830193.032742783,19.93z?uid=41669b01fbab15e816a1906e&querytype=detailConInfo)

家常的北京式炸酱面，稀里糊涂上了米其林必比登。总店，和商业化运作的*混蛋*分店完全不同，这里只有正宗的版本，小碗浮着油的炸酱、黄瓜码、心里美萝卜，面是锅挑儿。记得加腊八蒜。最近看起来被搬去了原址的对门。
:::

#### 菊儿人家

```yaml
lat: 39.938606
lng: 116.397786
```

:::details[卤肉饭]
> 菊儿人家（南锣鼓巷店），东城区菊儿胡同 63 号  
> [高德](https://ditu.amap.com/ssr/place/B000A8ZNMI) [百度](https://map.baidu.com/poi/%E8%8F%8A%E5%84%BF%E4%BA%BA%E5%AE%B6%C2%B7%E5%8C%97%E4%BA%AC%E8%83%A1%E5%90%8C%E8%8F%9C(%E5%8D%97%E9%94%A3%E9%BC%93%E5%B7%B7%E5%BA%97)/@12958863.61230833,4830468.588681916,21z?uid=881a28e7a9a3825ef842b2aa&querytype=detailConInfo)

温馨的卤肉饭小店。初中时就开着，据说是母亲为大病初愈的女儿准备的私房菜。有素肉的版本。
:::

### 正餐

- **烤鸭**。大鸭梨、天外天、鸭王是老牌的平价北京烤鸭店。
- **铜锅涮肉**。除去聚宝源，南门涮肉是不错的，只是山寨太多。
- **羊蝎子**。老诚一锅和浩爷是同一家的平价和高端版本。
- **饺子**。如果金谷园过于火爆，可以尝试鸿毛饺子。

#### 聚宝源

```yaml
lat: 39.8853572
lng: 116.3570952
```

:::details[铜锅涮肉]
> 聚宝源（总店），西城区牛街 5-2 号  
> [高德](https://ditu.amap.com/ssr/place/B000A67FB7) [百度](https://map.baidu.com/poi/%E8%81%9A%E5%AE%9D%E6%BA%90(%E7%89%9B%E8%A1%97%E5%88%9B%E5%A7%8B%E5%BA%97)/@12954366.914999997,4822711.38,19z?uid=37d60a46c16c38791e1d1155)

比较靠谱的铜锅涮羊肉。肉的质量不错。请蘸麻酱，配麻酱火烧。
:::

#### 四季民福

```yaml
lat: 39.8948582
lng: 116.3914035
```

:::details[烤鸭]
> 四季民福烤鸭店（前门店），西城区大栅栏街 1 号  
> [高德](https://ditu.amap.com/ssr/place/B0FFK2MS0Z) [百度](https://map.baidu.com/poi/%E5%9B%9B%E5%AD%A3%E6%B0%91%E7%A6%8F%E7%83%A4%E9%B8%AD%E5%BA%97(%E5%89%8D%E9%97%A8%E5%BA%97)/@12958174.45,4824126.34,20.75z?uid=fc61cd69797f070314b54b43&querytype=detailConInfo)

烤鸭。倒不是他家烤鸭冠绝群雄，只是这里靠近前门，露台上可以看到中国尊。
:::

#### 刘记炙子烤肉

```yaml
lat: 39.8868702
lng: 116.3790156
```

:::details[炙子烤肉]
> 刘记炙子烤肉（虎坊桥店），西城区腊竹胡同 85 号  
> [高德](https://ditu.amap.com/ssr/place/B000AA165J) [百度](https://map.baidu.com/poi/%E5%88%98%E8%AE%B0%E7%82%99%E5%AD%90%E7%83%A4%E8%82%89(%E8%99%8E%E5%9D%8A%E6%A1%A5%E5%BA%97)/@12956801.779999992,4822961.181366975,21.23z?uid=9c9eeaff5d5731872902e144&querytype=detailConInfo)

游离于三家炙子烤肉老牌（烤肉季、烤肉宛、烤肉刘）之外的虎坊桥武吃名店。上次来是 2016 年的夏末，似乎还开在路南，也没有这么火爆。一大桌子人围着箅子，急赤白脸地吃才对。记得烤酸菜。
:::

#### 大天丰餐厅

```yaml
lat: 39.874607
lng: 116.361893
```

:::details[北京家常菜]
> 西城区里仁街信建里 3 号楼  
> [高德](https://ditu.amap.com/ssr/place/B000A366E8) [百度](https://map.baidu.com/poi/%E5%A4%A7%E5%A4%A9%E4%B8%B0%E9%A4%90%E5%8E%85(%E9%87%8C%E4%BB%81%E8%A1%97%E5%BA%97)/@12954993.585743204,4821181.699983401,21z?uid=504d6113df3708aa475726b8)

~~宣武区~~西城区南部的一家老牌北京家常菜。干炸蘑菇、糖醋里脊非常正。
:::

#### 郭林家常菜

```yaml
lat: 39.937824
lng: 116.339987
```

:::details[北京家常菜]
> 郭林家常菜（西直门店），西城区西外大街德宝新园乙 15 号  
> [高德](https://ditu.amap.com/ssr/place/B000A7C7JD) [百度](https://map.baidu.com/poi/%E9%83%AD%E6%9E%97%E5%AE%B6%E5%B8%B8%E8%8F%9C(%E8%A5%BF%E7%9B%B4%E9%97%A8%E5%BA%97)/@12952471.563694105,4830441.40579108,16.33z?uid=0f9e26c030dfaecb44e27472&querytype=detailConInfo)

从西外（西直门外大街）发家的老牌家常菜馆。北京风味的宫保鸡丁，当然还有糖醋里脊。
:::

#### 金谷园饺子馆

```yaml
lat: 39.9650242
lng: 116.3543937
```

:::details[饺子]
> 金谷园饺子馆（北邮总店），海淀区北三环中路 44 号文教园 K 座  
> [高德](https://ditu.amap.com/ssr/place/B0ID5SO8TA) [百度](https://map.baidu.com/poi/%E9%87%91%E8%B0%B7%E5%9B%AD%E9%A5%BA%E5%AD%90%E9%A6%86(%E5%8C%97%E9%82%AE%E6%80%BB%E5%BA%97)/@12954068.955,4834221.29,19z?uid=e95a7daf182718975bbbbca6&querytype=detailConInfo)

冬至排队盛况超过*美利坚合众国驻华大使馆*的饺子店。鲅鱼水饺、猪肉马蹄玉米都是招牌。饺子都可以做成煎过的锅贴，牛肉一般更适合。椒麻鸡是麻酱调的，并非麻辣。果仁菠菜香脆的花生搭配醋味的菠菜，适合搭配饺子。如果排队太过夸张，也可以考虑去东源大厦的分店。
:::

#### 利桥顺酒楼

```yaml
lat: 39.928686
lng: 116.295556
```

:::details[驴肉火烧]
> 利桥顺酒楼（北洼路店），海淀区北洼路 40 号  
> [高德](https://ditu.amap.com/ssr/place/B000A8X6XY) [百度](https://map.baidu.com/poi/%E5%88%A9%E6%A1%A5%E9%A1%BA%E9%85%92%E6%A5%BC(%E5%8C%97%E6%B4%BC%E8%B7%AF%E5%BA%97)/@12947507.3272949,4829037.42947412,20.33z?uid=fd007c5e7dcb1675a8f72938&querytype=detailConInfo)

冠绝北京的保定驴肉火烧。就在本人的初中高中对面。
:::

#### 基辅罗斯

```yaml
lat: 39.9111615
lng: 116.2996535
```

:::details[中式俄餐]
> 海淀区玉渊潭南路普惠南里 13 号  
> [高德](https://ditu.amap.com/ssr/place/B000A15025) [百度](https://map.baidu.com/poi/%E5%9F%BA%E8%BE%85%E7%BD%97%E6%96%AF%E9%A4%90%E5%8E%85(%E7%BF%A0%E5%BE%AE%E5%BA%97)/@12947948.455,4826457.29,19z?uid=6113ef771557890d8f7727a0&querytype=detailConInfo)

除了贵得吓人的莫斯科餐厅以外，基辅罗斯餐厅是比较老牌且相对廉价的中式俄餐。罐焖牛肉和奶汁烤杂拌。
:::


#### 惠丰堂

```yaml
lat: 39.907669
lng: 116.297785
```

:::details[京鲁菜]
> 惠丰堂饭庄（翠微路店），海淀区翠微路 22 号  
> [高德](https://ditu.amap.com/ssr/place/B0J09AUNWK) [百度](https://map.baidu.com/poi/%E6%83%A0%E4%B8%B0%E5%A0%82%E9%A5%AD%E5%BA%84%C2%B7%E7%83%A4%E9%B8%AD%C2%B7%E4%BA%AC%E5%91%B3%E8%8F%9C(%E7%BF%A0%E5%BE%AE%E8%B7%AF%E5%BA%97)/@12947760.217661556,4825927.754290507,19.64z?uid=3f826ed3a06d675fd0f49ea1&querytype=detailConInfo)

早年八大堂的遗存，公私合营后迁到翠微路。许久以前在总店吃过两次席，干炸丸子是不错的。分店出品质量据说不够稳定。
:::

#### 同和居

```yaml
lat: 39.912888
lng: 116.333891
```

:::details[京鲁菜]
> 同和居（月坛店），西城区月坛南街 1 号  
> [高德](https://ditu.amap.com/ssr/place/B000A6D3FB) [百度](https://map.baidu.com/poi/%E5%8C%97%E4%BA%AC%E5%90%8C%E5%92%8C%E5%B1%85%E9%85%92%E5%BA%97(%E6%9C%88%E5%9D%9B%E5%8D%97%E8%A1%97%E5%84%BF%E7%AB%A5%E5%8C%BB%E9%99%A2%E5%BA%97)/@12951767.757463183,4826710.870569882,17.74z?uid=fa835ce211f3c4afe812e46e)

早年八大居的遗存，也是吃席的餐厅。用鸡蛋做成的三不沾是他家独树一帜的甜点。
:::


### 异乡风味

#### 留学生咖喱屋

```yaml
lat: 39.943260
lng: 116.300041
```

:::details[日本菜，咖喱猪排饭]
> 海淀区紫竹院路 31 号，地下一层美食城  
> [高德](https://ditu.amap.com/ssr/place/B0IAT7VSG5) [百度](https://map.baidu.com/poi/%E7%95%99%E5%AD%A6%E7%94%9F%E9%A4%90%E5%8E%85%E5%92%96%E5%96%B1%E5%B1%8B(%E5%8D%8E%E6%BE%B3%E4%B8%AD%E5%BF%83%E7%BE%8E%E9%A3%9F%E5%9F%8E%E5%BA%97)/@12948116.874478078,4831267.716695357,17.23z?uid=a639bc4afa7037cc96ca07de)

从北外开出来的咖喱猪排饭小店，分量比较大。
:::

#### 双马餐厅

```yaml
lat: 39.998328
lng: 116.334266
```

:::details[日本菜，咖喱猪排饭]
> 海淀区东王庄小区 33 号楼 108  
> [高德](https://ditu.amap.com/ssr/place/B0FFHW5JUV) [百度](https://map.baidu.com/poi/%E4%BA%94%E9%81%93%E5%8F%8C%E9%A9%AC%E9%A4%90%E5%8E%85(%E4%BA%94%E9%81%93%E5%8F%A3%E5%BA%97)/@12952101.772370128,4839067.517664967,16.74z?uid=ed2c057c0b076090aa059d28)

五道口附近有点年头、有点名气的咖喱饭小店。
:::

#### 安妮

```yaml
lat: 39.912888
lng: 116.333891
```

:::details[意大利菜]
> 安妮意大利餐厅(五道口东源大厦店)，海淀区成府路 35 号东源大厦 3 层  
> [高德](https://ditu.amap.com/ssr/place/B0JRJDI0JD) [百度](https://map.baidu.com/poi/%E5%AE%89%E5%A6%AE%E6%84%8F%E5%A4%A7%E5%88%A9%E9%A4%90%E5%8E%85(%E4%BA%94%E9%81%93%E5%8F%A3%E4%B8%9C%E6%BA%90%E5%A4%A7%E5%8E%A6%E5%BA%97)/@12951407,4838052.51,18.28z?uid=68a7b29746df53c440afe6ee&querytype=detailConInfo)

许多朋友欲罢不能的意大利食堂，意面小有名气。荷清路上离清华东南门更近的地方也有一家分店。
:::

#### ZamZam 印巴餐厅

```yaml
lat: 40.003533
lng: 116.345864
```

:::details[巴基斯坦菜]
> 海淀区学清路 41 号  
> [高德](https://ditu.amap.com/ssr/place/B0HBPCCSM4) [百度](https://map.baidu.com/poi/Zam%20Zam%20Restaurant%E5%8D%B0%E5%B7%B4%E6%B8%85%E7%9C%9F%E9%A4%90%E5%8E%85/@12953148.015,4839782.02,19z?uid=5619645fde1aef1e2911d17d&querytype=detailConInfo)

一家南亚风情的自助咖喱店。
:::
