Kursta kullanılacak yazılımlar ve kütüphaneler şu şekilde olacak:
* Package manager olarak conda kullanılacak. 
  [Miniconda](https://docs.conda.io/en/latest/miniconda.html) indirebilirsiniz.
  **Ancak Python 3.\* için olması gerekli.**
* En az iki tane birbirinden bağımsız _environment_ gerekli olacak. Birincisinin içerisinde aşağıda sıralanan package'ler olmalı (ML):
     * Pandas
     * Numpy
     * Scipy
     * scikit-learn
     * statsmodels
     * xgboost
     * Jupyter notebook

* İkinci _environment_'ta ise şunlar olmalı:
    * Tensorflow (ekran kartı varsa ve NVIDIA yüklüyse Tensorflow-GPU)
    * Keras
    * Pandas
    * OpenCV
    * Jupyter notebook
    * scikit-learn




### Miniconda 3.7
İndirmek için aşağıdaki bağlantıyı kullanabilirsiniz.
* [GNU/Linux](https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh)
* [Windows](https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe)
* [macOS](https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh)

**Windows:** Kurulumunu yaptıktan sonra Anaconda Prompt (Miniconda3)'yı çalıştıralım.

**GNU/Linux ve macOS:** Dosyanın bulunduğu klasörde terminal açalım ve kurulumu gerçekleştirelim (Bu örnek GNU/Linux ile, eğer macOS kullanıyorsanız dosya adını değiştirin.):
```
$ chmod +x Miniconda3-latest-Linux-x86_64.sh
$ ./Miniconda3-latest-Linux-x86_64.sh
```
Son olarak kullandığınız kabuk (shell) yazılımının ayar dosyasına, Miniconda çalıştırılabilir dosyalarının klasörünü PATH değişkenine ekleyen satırı yazmamız gerekecek. Klasörün "~/miniconda3/bin" yolunda olduğunu varsayıyorum, yoksa klasörün tam yolunu yazmanız lazım.

Bash için:
```
$ echo 'export PATH=$PATH:~/miniconda3/bin' >> ~/.bashrc
```
Zsh için:
```
$ echo 'export PATH=$PATH:~/miniconda3/bin' >> ~/.zshrc
```
Hangi kabuğu kullandığınızı bilmiyorsanız şu komutla öğrenin:
```
$ echo $SHELL
```
Ardından terminali yeniden başlatın. Eğer aşağıdaki komutla, sürüm çıktısını alıyorsanız, Miniconda düzgünce kurulmuş demektir.
```
$ conda --version
```
Örnek çıktı -> conda 4.7.10

### Miniconda Ortamı Oluşturma
Varsayılan Miniconda ortamını (environment) kullanmak yerine, kurs için ayrı iki ortam oluşturacağız. Öncelikle yüklü ortamları kontrol edelim:
```
conda env list
```
Örnek çıktı:
```
# conda environments:
#
base                  *  C:\Users\nur\Miniconda3
```
Ardından yeni ve birinci ortamımızı oluşturalım:
```
conda create --name tbd-env1 --clone base
```
Gerekli indirmeler yapıldıktan sonra, ortamın kurulup kurulmadığını kontrol edelim:
```
conda env list
```
Örnek çıktı:
```
# conda environments:
#
base                  *  C:\Users\nur\Miniconda3
tbd-env1                 C:\Users\nur\Miniconda3\envs\tbd-env1
```
**base** ortamının sağındaki yıldız (asteriks) işareti, bu ortamın şu anda etkin olduğunu belirtiyor. 
**tbd-env1** ortamına geçiş yapmak, yani bu ortamı etkinleştirmek, için şu komutu verin:
```
conda activate tbd-env1
```
Bunu yaptıktan sonra prompt girdisinin hemen başında **(tbd-env1)** yazacaktır. **conda env list** komutunu tekrar verirseniz, bu sefer yıldız **tbd-env1** ortamının sağında olacaktır.

Ortamdan çıkmak için şu komutu kullanabilirsiniz:
```
conda deactivate
```
#### Aynı şekilde ikinci bir ortam oluşturalım. Bu ortama **'tbd-env2'** adını verebiliriz.


### Birinci Ortam İçin Gerekli Yazılımların Kurulumu
Öncelikle eğer pasifse, **tbd-env1** ortamını etkinleştirin. Yukarıda listelediğimiz, bu ortamda gerekli paketleri kurmak için, aşağıdaki komutu her bir paket için sırayla kullanabiliriz: 
```
conda install paket_adi (Örn. conda install jupyter)
```
Veya aynı anda birden fazla paket kurulumu için aşağıdaki komutu kullanabiliriz:
```
conda install paket_adi1 paket_adi2 ..
```
Paketlerin kurulup kurulmadığını kontrol etmek için şu komutu verin:
```
conda list
```

### İkinci Ortam İçin Gerekli Yazılımların Kurulumu
Öncelikle eğer pasifse, **tbd-env2** ortamını etkinleştirin. Yukarıda listelediğimiz, bu ortamda gerekli paketleri kurmaya  pandas, Jupyter notebook ve scikit-learn paketlerinden başlayalım. Bunun için şu komutu verin:
```
conda install pandas jupyter scikit-learn
```
Ardından OpenCV, Tensorflow ve Keras paketlerini kurmaya başlayalım.
OpenCV paketini kurmak için çalıştıracağımız komut:
```
conda install -c conda-forge opencv
```
Tensorflow ve Keras paketlerini kurmak için çalıştıracağımız komut:
(Tensorflow, Keras'ın dependency'si olduğu için yüklenecektir, bu sebeple onu yazmadık.)
```
conda install keras
```
Paketlerin kurulup kurulmadığını kontrol etmek için şu komutu verin:
```
conda list
```