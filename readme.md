
1. 3 kategory dagi newslar ##yes
2. 2 kategoryadagi yangiliklar soni
3. category id si 2 dan katta bulgan newslar 
4. salom suzi bor bulgan newslar
5. 3 categoryadagi 1 news
6. 1 categoryadagi id si 2 dan katta bulgan newslar 
7. category id 1 va 4 bulgan newslar soni
8. 1 category da news bormi yuqmi tekshirish
9. categoryaning titleda category 2 bulgan newslar
10. newslarning titleda salom suzi bulgan categoryalar
11. category id si 2 va 4 bulgan newslar yoki title da 2 suzi borlar


1.  from django.db.models import Q, Count
>>> news_cat = newsModel.objects.filter(category_id=3)
>>> news_cat
<QuerySet [<newsModel: Iqtisod 1>, <newsModel: Iqtisod 2>, <newsModel: Iqtisod 3>]>

2. >>> count_cat2 = newsModel.objects.filter(category_id=2).count()
>>> print(count_cat2)
3
>>> 

3. cat3 = newsModel.objects.filter(category_id__gt=2)
>>> print(cat3)
<QuerySet [<newsModel: Iqtisod 1>, <newsModel: Iqtisod 2>, <newsModel: Iqtisod 3>]>
>>> 

4.  cat4 = newsModel.objects.filter(title__icontains="Tech")
>>> cat4
<QuerySet [<newsModel: Tech 1>, <newsModel: Tech 2>, <newsModel: Tech 3>]>
>>> 

5.  cat5 = newsModel.objects.filter(category_id=3).first()
>>> print(cat5)
Iqtisod 1
>>> 

6. >>> cat6 = newsModel.objects.filter(category_id=1 , id__gt=2)
>>> cat6
<QuerySet [<newsModel: Tech 3>]>
>>> 

7. >>> cat7 = newsModel.objects.filter(category_id__in=[1,4]).count()
>>> cat7
3
>>> 

8. >>> cat8 = newsModel.objects.filter(category_id=1).exists()
>>> cat8
True
>>> 

9. >>> cat9 = newsModel.objects.filter(category_id=2).values_list('title', flat=True)
>>> cat9
<QuerySet ['Sport 1', 'Sport 2', 'Sport 3']>
>>> 

10. >>> cat10 = newsModel.objects.filter(title__icontains="Tech").values_list('category_id', flat=True).distinct()
>>> cat10
<QuerySet [1]>
>>> 



1. sql surov bilan news jadvalidagi barcha malumotlarni olish
2. sql surov bilan news jadvalidagi malumotlarni oling catigorya id ni urnida catigoryani nomi kelsin
3. har bir catigoryadagi newslarning urtachasi kurishlar soni 50 dan katta bulganlari chiqarilsin 
4. catigoria id si 2 dan katta bulgan newslarning eng kup kurilganlarini 100 dan katta bulganlari chiqarilsin
5. har bir katigoryadagi eng kam kurilganlari va shularning 30 dan kichiklari chiqarilsin
6. har bir catigoryadagi newslar soni 1 dan katta bulganlari chiqarish
7. har bir catigoryadagi eng kup kurilgani va eng kam kurilgani urtasidagi farq chiqarish


1. >>> news_with_category = newsModel.objects.select_related('category').all()
>>> for news in news_with_category:
...     print(news.id, news.title, news.content, news.category.name, news.views)
... 
1 Tech 1 Tech yangilik 1 Texnologiya 0
2 Tech 2 Tech yangilik 2 Texnologiya 0
3 Tech 3 Tech yangilik 3 salom Texnologiya 0
4 Sport 1 Sport yangilik 1 Sport 0
5 Sport 2 Sport yangilik 2 salom Sport 0
6 Sport 3 Sport yangilik 3 Sport 0
7 Iqtisod 1 Iqtisod yangilik 1 salom Iqtisod 0
8 Iqtisod 2 Iqtisod yangilik 2 Iqtisod 0
9 Iqtisod 3 Iqtisod yangilik 3 Iqtisod 0
10 Tech 4 Content 1 Texnologiya 10
11 Tech 5 Content 1 Texnologiya 50
12 Tech 6 Content 1 Texnologiya 777
13 Sport 4 Content 1 Sport 5
14 Sport 5 Content 1 Sport 1200
15 Sport 6 Content 1 Sport 9999
16 Iqtisod 4 Content 1 Iqtisod 12
17 Iqtisod 5 Content 1 Iqtisod 12
18 Iqtisod 6 Content 1 Iqtisod 1495
>>> 

2. >>> news_with_category = newsModel.objects.select_related('category').all()
>>> for news in news_with_category:
...     print(news.id, news.title, news.content, news.category.name, news.views)
... 
1 Tech 1 Tech yangilik 1 Texnologiya 0
2 Tech 2 Tech yangilik 2 Texnologiya 0
3 Tech 3 Tech yangilik 3 salom Texnologiya 0
4 Sport 1 Sport yangilik 1 Sport 0
5 Sport 2 Sport yangilik 2 salom Sport 0
6 Sport 3 Sport yangilik 3 Sport 0
7 Iqtisod 1 Iqtisod yangilik 1 salom Iqtisod 0
8 Iqtisod 2 Iqtisod yangilik 2 Iqtisod 0
9 Iqtisod 3 Iqtisod yangilik 3 Iqtisod 0
10 Tech 4 Content 1 Texnologiya 10
11 Tech 5 Content 1 Texnologiya 50
12 Tech 6 Content 1 Texnologiya 777
13 Sport 4 Content 1 Sport 5
14 Sport 5 Content 1 Sport 1200
15 Sport 6 Content 1 Sport 9999
16 Iqtisod 4 Content 1 Iqtisod 12
17 Iqtisod 5 Content 1 Iqtisod 12
18 Iqtisod 6 Content 1 Iqtisod 1495
>>> 

3. >>> from django.db.models import Avg
>>> avg_views = newsModel.objects.values('category__name') \
...     .annotate(avg_views=Avg('views')) \
...     .filter(avg_views__gt=50)
>>> for item in avg_views:
...     print(item['category__name'], item['avg_views'])
... 
Iqtisod 253.16666666666666
Sport 1867.3333333333333
Texnologiya 139.5
>>> 

4. >>> popular_news = newsModel.objects.filter(category_id__gt=2, views__gt=100).order_by('-views')
>>> 
>>> for news in popular_news:
...     print(news.id, news.title, news.category.name, news.views)
... 
18 Iqtisod 6 Iqtisod 1495
>>> 

5. >>> from django.db.models import Min
>>> min_views = newsModel.objects.values('category__name') \
...     .annotate(min_views=Min('views')) \
...     .filter(min_views__lt=30)
>>> for item in min_views:
...     print(item['category__name'], item['min_views'])
... 
Iqtisod 0
Sport 0
Texnologiya 0
>>> 

6. >>> from django.db.models import Count
>>> news_count = newsModel.objects.values('category__name') \
...     .annotate(total_news=Count('id')) \
...     .filter(total_news__gt=1)
>>> for item in news_count:
...     print(item['category__name'], item['total_news'])
... 
Iqtisod 6
Sport 6
Texnologiya 6
>>> 

7. >>> from django.db.models import Max, Min, F
>>> views_diff = newsModel.objects.values('category__name') \
...     .annotate(max_views=Max('views'), min_views=Min('views')) \
...     .annotate(diff=F('max_views') - F('min_views'))
>>> for item in views_diff:
...     print(item['category__name'], item['diff'])
... 
Iqtisod 1495
Sport 9999
Texnologiya 777
>>> 
