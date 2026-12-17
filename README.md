# Global Cancer Mortality Analysis

**Power BI ilə qlobal xərçəngdən ölüm göstəricilərinin müqayisəli təhlili**

## Layihə haqqında

Bu layihənin məqsədi müxtəlif ölkələrdə xərçəngdən ölüm göstəricilərini cinslər və illər üzrə müqayisə etmək, zaman ərzində baş verən dəyişiklikləri araşdırmaq və ölkələr arasındakı fərqləri vizuallaşdırmaqdır.

Analiz Our World in Data platformasında yayımlanan və WHO Mortality Database əsasında hazırlanmış məlumatlardan istifadə edilməklə həyata keçirilib.

## Dashboard

![Global Overview](dashboard.png)

Dashboard interaktiv il seçimi və üç əsas vizualdan ibarətdir:

1. **Cancer Mortality Rate by Sex Over Time** — illər üzrə kişi və qadınlarda ölüm göstəricilərinin dəyişməsi.
2. **Top 10 Countries by Male Cancer Mortality** — kişi ölüm göstəricisinə görə ilk 10 ölkənin müqayisəsi.
3. **Top 10 Countries by Male-Female Mortality Gap** — kişi və qadın göstəriciləri arasındakı fərqə görə ölkələrin müqayisəsi.

## Dataset haqqında

| Göstərici | Məlumat |
|---|---|
| Müşahidələrin sayı | 4,943 |
| Ölkə və ərazilərin sayı | 117 |
| Əhatə olunan dövr | 1950–2024 |
| Əsas göstəricilər | Men, Women |
| Ölçü vahidi | 100,000 nəfərə düşən ölüm göstəricisi |

İstifadə olunan göstərici yaş strukturundakı fərqlərin təsirini azaltmaq üçün yaşa görə standartlaşdırılmış ölüm dərəcəsidir.

## Metodologiya

Analiz zamanı aşağıdakı işlər görülüb:

- Məlumatların Excel və Power Query vasitəsilə təmizlənməsi.
- Sütunların məlumat tiplərinin düzgün müəyyənləşdirilməsi.
- Boş dəyərlərin və təkrarlanan Entity-Year qeydlərinin yoxlanılması.
- Kişi və qadın göstəricilərinin müqayisəsi.
- Power BI vasitəsilə interaktiv vizualların hazırlanması.

Kişi və qadın göstəriciləri arasındakı fərq aşağıdakı düsturla hesablanıb:

`Sex_Gap = Men - Women`

- Müsbət nəticə: kişi ölüm göstəricisi daha yüksəkdir.
- Mənfi nəticə: qadın ölüm göstəricisi daha yüksəkdir.
- Sıfır: hər iki göstərici bərabərdir.

## İstifadə olunan texnologiyalar

- Microsoft Power BI
- Microsoft Excel
- Power Query (M)
- DAX

## Məlumat mənbəyi

[Our World in Data — Death rate from cancer by sex](https://ourworldindata.org/grapher/death-rate-from-cancer-by-sex)

Orijinal məlumat mənbəyi: WHO Mortality Database.

## Məhdudiyyətlər

- Məlumatların əhatə dairəsi ölkələr və illər üzrə dəyişir.
- 2024-cü ildə yalnız 17 entity üzrə məlumat mövcuddur. Buna görə həmin il tam qlobal müqayisə kimi qəbul edilməməlidir.
- Ölkələr üzrə müqayisələrdə bərabər çəkili ortalamalardan istifadə olunur. Bu nəticələr əhali sayına görə çəkiləndirilmiş qlobal göstəricilər deyil.
- Yaşa görə standartlaşdırma ölk