# 🚨 Giriş ve Uyarılar 

**🌟 Karaca Çaysever Robotea Pro Connect 4in1 için ESPHome ile Akıllı Çaycı Modifikasyonu**  
Bu rehber, Karaca Çaysever Robotea Pro Connect 4in1 cihazınızı ESPHome ile akıllandırmanıza olanak tanır. Ancak işlem sırasında dikkat edilmesi gereken kritik noktaları göz önünde bulundurarak ilerlemeniz gerekmektedir.

---

## 🔖 Cihaz Garanti Durumu  
📢 **UYARI**: Cihazınıza bu rehberde belirtilen işlemleri uyguladığınızda cihazınızın **garantisi geçersiz olacaktır**. Bu durumu kabul ederek devam etmelisiniz.

---

## ⚠️ Sorumluluk Reddi  
- Bu proje, cihazın çalışma prensibini anlamak için **tersine mühendislik** yöntemleriyle geliştirilmiştir.
- Rehberde belirtilen adımları uygularken oluşabilecek herhangi bir arıza, garanti kaybı veya başka bir sorundan **sorumlu değiliz**.

---

## ⚡ Elektrik Güvenliği  
**Cihaz üzerinde çalışmadan önce aşağıdaki kurallara dikkatle uyun:**
1. **🛑 Cihazın fişi kesinlikle prizden çekilmiş olmalıdır.**  
   🔌 Enerjili cihaz üzerinde işlem yapmak ölümcül tehlike yaratabilir.
2. ESP32 bağlantılarını yapmadan önce cihazın tamamen enerjisiz olduğundan emin olun.  
   🔧 **Metal aletler** kullanmaktan kaçının.
3. Bağlantı işlemleri sırasında kısa devre yapmamaya dikkat edin.

---

## 🔍 Desteklenen Model  
Bu rehber yalnızca **Karaca Çaysever Robotea Pro Connect 4in1** cihazı için tasarlanmıştır. Diğer modellerde bağlantı noktaları ve yazılım uyumluluğu farklılık gösterebilir. Bu durumlarda farklı modellere uygulama yaparken dikkatli olunuz.

---

## 🌟 Projenin Özellikleri  
| 🛠 **Özellik**               | 💡 **Açıklama**                                                                                                                |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| **🔋 Enerji Tasarrufu**      | Gereksiz elektrik tüketimini engelleyen algoritmalar sayesinde enerji tasarrufu sağlanır.                                     |
| **🔥 Rezistans Koruması**    | Su seviyesi bittiğinde rezistans otomatik olarak kapanır, böylece cihaz zarar görmekten korunur.                              |
| **🍵 Çay Demleme Seviyeleri**| 1/4, 2/4, 3/4 ve Max olmak üzere 4 farklı demleme seviyesi sunulur. Kullanıcı çayın yoğunluğunu ve miktarını kontrol edebilir.|
| **🏠 Akıllı Ev Entegrasyonu** | ESPHome ile Home Assistant desteği sunularak cihaz uzaktan kontrol edilebilir. Ayrıca sıcaklık bilgisi ve otomasyon desteği eklenmiştir. |
| **🔊 Görsel ve Sesli Bildirim**| Çay demleme işlemleri sırasında görsel LED'ler ve sesli uyarılar ile kullanıcı bilgilendirilir.                                |

---

## 📸 Görseller ve Bağlantı Noktaları  

### 1. **ESP32 Bağlantı Noktaları**  
Cihaz içerisindeki bağlantı noktaları aşağıdaki görselde işaretlenmiştir. Lütfen bağlantıları doğru bir şekilde yapın:  
<img src="https://github.com/user-attachments/assets/4a621fdb-3994-4764-8a13-fdb9e9382039" width="500">


### 2. **ESP32 Flashlama Araçları**  
ESP32'yi flashlamak için aşağıdaki donanımlardan birini kullanabilirsiniz:  
- **HW-417**  
<img src="https://github.com/user-attachments/assets/4da44f11-11d5-4b8f-a21d-1efba2886c59" width="300">

- **HW-305**  
<img src="https://github.com/user-attachments/assets/00d5a7d1-ed77-4af9-bff0-00d102125446" width="300">

### 3. **Home Assistant Görünümü**  
Home Assistant entegrasyonundan sonra cihazınızın kontrol paneli şu şekilde görünecektir:
  
<img src="https://github.com/user-attachments/assets/02146911-fe3f-4a73-9bfb-2f06e19a47cc" width="300">
<img src="https://github.com/user-attachments/assets/853bab76-1e9c-43cd-ba67-4e66cdca0bd4" width="300">
<img src="https://github.com/user-attachments/assets/c055abd1-e377-469d-934c-e1b0359a0dcf" width="300">

### 4. **Çaycı Görünümü**  
<img src="https://github.com/user-attachments/assets/19c6a741-9d1c-4406-b65f-ccca9d37e8c2" alt="Karaca RoboTea" width="500">

---

## 💡 Kullanıcı Katkıları  
Kullanıcılar projeye şu yollarla katkıda bulunabilir:  
- **🔧 Sorun Bildirimi:** GitHub üzerinden sorunlarınızı bildirebilirsiniz.  
- **🔗 Fork ve PR:** Yazılımda iyileştirmeler yaparak Pull Request (PR) oluşturabilirsiniz.  
