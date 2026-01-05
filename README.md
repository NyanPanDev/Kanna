# Kanna

Simple Booru viewer and downloader.

![KANNA](README_icon.jpg)

-----------------------------------------------------------------------

# Building Kanna

```PS
npm install
npm run dev

# To run tests
npm run test

# To compile into an executable (outputted to /dir)
npm run build:unpack

# To create an installer
npm run build:win
npm run build:mac
npm run build:linux
```

# Using Kanna

- Use dropdown to apply pre-selected Boorus.
- Add new domains using the '+' button.
- Search for images using tags (multiple tags separated with a '+', e.g "hololive + megumin")
- Click on any image to download to desired location.

![KANNA_EXAMPLE](kanna_example.PNG)

# Limitations

The booru extension used in Kanna, [kaori](https://github.com/iCrawl/kaori), supports a small number of boorus. Writing an API to accept new boorus is too time consuming, so most boorus are not supported.

---------------------------------------------
