# Nedir?


# Ne için kullanılır?
* Amazon, Netflix, eBay gibi ticari siteler başta olmak üzere bir çok popüler siteler **AutoComplete** kutularına büyük önem vermektedir. Son kullanıcının bir ürüne veya category'e hızlı bir şekilde erişmesi satış oranlarını pozitif etkiler.


# Terimler?
* Elasticsearch-Completion Suggester
* * ngrams, prefix queries ve completion suggester gibi yollarla implemente edilebilir.
* * completion suggester'ın fast lookup işlemini gerçekleştirmek için **FST(Finite state transducer)** adı verilen **in-memory** data yapısına ihtiyaç duyulur.
* * Örneğin: FST üzerinde "hotel", "marriot", "mercure","munchen Sam" kelimeleri olsun. Suggester in-memory üzerinde kullanıcı tarafından girilen text input göre soldan sağa doğru bir maching işlemi uygular. 
* * * kullanıcı "h" text girdiğinde match olacak tek olasalık "hotel" olduğu için kelimeyi anında tamamlar. Eğer "m" girmiş ise mu sefer m ile bağlayan "marriot", "mercure","munchen" kelimelerini listeler.
* * **Completion dezavantajı: ** matching işlemi her zaman soldan sağa doğru yapılır. "Sam" text input girildiği zaman "munchen Sam" match olmayacaktır. Fakat suggest edilmek istenen tüm kombinasyonlar completion suggester ile tek bir suggest output için indexlenirse bu işlem gerçekleştirilebilir.
