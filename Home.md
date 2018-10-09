# Nedir?


# Ne için kullanılır?
* Amazon, Netflix, eBay gibi ticari siteler başta olmak üzere bir çok popüler siteler **AutoComplete** kutularına büyük önem vermektedir. Son kullanıcının bir ürüne veya category'e hızlı bir şekilde erişmesi satış oranlarını pozitif etkiler.


# Terimler?
* Elasticsearch-Completion Suggester
* * ngrams, prefix queries ve completion suggester gibi yollarla implemente edilebilir.
* * completion suggester'ın fast lookup işlemini gerçekleştirmek için **FST(Finite state transducer)** adı verilen **in-memory** data yapısına ihtiyaç duyulur.
* * Örneğin: FST üzerinde "hotel", "marriot", "mercure","munchen" kelimeleri olsun.
