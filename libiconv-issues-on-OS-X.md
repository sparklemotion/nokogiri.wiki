If nokogiri gives you guff about having a too-old version of libiconv, you'll have to install a new one.

Using Homebrew, you'll have to tap the dupes repo.

```bash
brew tap homebrew/dupes
brew install libiconv
gem install nokogiri -- --with-xml2-include=/usr/local/Cellar/libxml2/2.7.8/include/libxml2 --with-xml2-lib=/usr/local/Cellar/libxml2/2.7.8/lib --with-xslt-dir=/usr/local/Cellar/libxslt/1.1.26 --with-iconv-include=/usr/local/Cellar/libiconv/1.14/include --with-iconv-lib=/usr/local/Cellar/libiconv/1.14/lib
```
Actually, for me the gem install worked without the other command line arguments, just the iconv argument.  Thus:
```
gem install nokogiri -- --with-iconv-dir=/usr/local/Cellar/libiconv/1.14/
```
