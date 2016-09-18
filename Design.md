# Mac app UI

## Nothing playing
<img src="https://cloud.githubusercontent.com/assets/1548468/18617669/22b665a4-7d8a-11e6-8033-0962d9c14be3.png" width=300>

Background is #141414

```css
font-family: SFUIText-Light;font-size: 16px;opacity: 0.35;color:#fff
```
listener count is #fff, opacity 1, 
DJ URL is SFUIText-Bold

<img src="https://cloud.githubusercontent.com/assets/1548468/18617670/22c6da06-7d8a-11e6-986b-c6f15fcb927e.png" width=300>
The label stays centered and changes its width according to the window width

# Playing
<img src="https://cloud.githubusercontent.com/assets/1548468/18617671/22d11480-7d8a-11e6-889e-7b43ca1b6063.png" width=300>

The album art always takes up the entire window, and is cropped by it. I think `background-size: cover;` does exactly that. 

There is `opacity: 0.71; background: #000000;` layer on top of the album art to protect the text