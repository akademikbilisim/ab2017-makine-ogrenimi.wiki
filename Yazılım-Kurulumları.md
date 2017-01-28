Kurs için Anaconda adlı Python 2.7 dağıtımını kullanacağız. Şu adresten indirin:

[https://www.continuum.io/downloads](https://www.continuum.io/downloads)

Hangi işletim sistemini kullandığınız farketmez. Zorunlu değil ama eğer GNU/Linux sisteminiz varsa ona kurmanız tavsiye edilir.

**Önemli:**
* Anaconda sürümü olarak **Python 2.7**'i seçmeyi unutmayın.
* İşletim sisteminize göre **32 Bit** veya **64 Bit** olarak seçin.
* Herhangi bir **IDE** (Bütünleşik Geliştirme Ortamı) kurmanıza gerek yoktur, kursu web tarayıcısı üstünden Jupyter Notebook sistemiyle yapacağız. Sadece bazı durumlarda basit bir metin editörü gerekebilir, bunun için istediğiniz editörü kullanabilirsiniz. Şayet kararsızsanız şu editörü deneyebilirsiniz: [Atom](https://atom.io/)
* **PATH** ayarlarını düzgün yaptığınızdan emin olun. **conda --version** komutunu konsoldan çalıştırdığınızda sürümü görmeniz gerekiyor.
* **Şart Değil:** Bilgisayarınızda yer sıkıntısı varsa ve genel olarak Conda sistemini kullanmayı biliyorsanız, Anaconda yerine [Miniconda](http://conda.pydata.org/miniconda.html) da kullanabilirsiniz. Miniconda kullanırsanız, şu paketleri elle kurmanız gerekmekte: **numpy**, **scikit-learn** ve **jupyter**

## Conda Ortamı Oluşturma

Bu kısım şart değildir fakat yapmanız tavsiye edilir. Conda sisteminde farklı projeler ve çalışmalar için ayrı çalışma ortamları (environment) oluşturabilirsiniz. Bu sayede her bir ortamda farklı paketler ve sürümler, hatta farklı Python yorumlayıcıları (interpreter) kullanmanız mümkün.

Kurs için ayrı bir ortam oluşturmak için öncelikle Conda sisteminin aktif olduğu bir terminali açın ve şu komutu verin:

```bash
conda --version
```

Çıktı olarak Conda sisteminin sürümünü vermesi lazım. Eğer burada komut bulunamadı gibi bir hata alırsanız, Conda sistemini düzgün kuramamışsınız demektir.

Yeni bir ortam oluşturmak için şu komutları verin:

```bash
conda create --name ab2017-pmo numpy scikit-learn jupyter
```

**Proceed** ifadesi için **y** harfine ve ardından da Enter'a basın. Eksik paketler varsa internetten indirecektir. Son olarak oluşturduğunuz ortamı etkinleştirmek için şu komutu verin (işletim sisteminize göre):

```bash
# Linux ve OSX'de
source activate ab2017-pmo
# Windows'da
activate ab2017-pmo
```

Bunu yaptıktan sonra terminal giriş satırının (promt) hemen solunda **(ab2017-pmo)** ifadesini görmeniz lazım.