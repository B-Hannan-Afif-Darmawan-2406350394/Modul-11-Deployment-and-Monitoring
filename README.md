# REFLECTION 1
1. Compare the application logs before and after you exposed it as a Service. Try to open the app several times while the proxy into the Service is running. What do you see in the logs? Does the number of logs increase each time you open the app?

- Yang terlihat di logs adalah HTTP request (GET). Ya, karena dia akan mencatat HTTP request yang terjadi pada aplikasi. 

2. Notice that there are two versions of `kubectl get` invocation during this tutorial section. The first does not have any option, while the latter has `-n` option with value set to `kube-system`. What is the purpose of the `-n` option and why did the output not list the pods/services that you explicitly created?

- -n adalah singkatan dari namespace. Namespace dalam kubernetes berfungsi sebagai "ruang kerja" di dalam satu cluster fisik yang sama. Fitur ini digunakan untuk mengelompokkan dan mengisolasi sumber daya. Opsi -n digunakan untuk memberi tahu perintah kubectl agar melakukan pencarian atau menjalankan instruksi hanya di dalam namespace spesifik yang disebutkan setelah opsi tersebut. Dalam contoh ini, namespace = `kube-system`.

- Karena dengan menambahkan `-n kube-system`. Kubernetes hanya fokus ke dalam namespace `kube-system`.

# REFLECTION 2

1. What is the difference between Rolling Update and Recreate deployment strategy?

- Recreate deployment strategy: Kubernetes mematikan semua pod versi lama secara bersamaan dulu. Lalu setelah semua pod mati, baru kubernetes membuat pod versi baru.

- Rolling Update: Kubernetes mengganti Pod secara bertahap (satu per satu atau dalam batch kecil). Ia akan membuat beberapa Pod baru, mematikan beberapa Pod lama, lalu membuat Pod baru lagi, begitu seterusnya sampai semua Pod diperbarui.

2. Try deploying the Spring Petclinic REST using Recreate deployment strategy and document your attempt.

![Recreate Deployment Strategy](image.png)

- Bisa dilihat dari screenshot tersebut, bahwa ke empat pods langsung dimatikan secara langsung, lalu dibuat keempatnya lagi setelah semuanya mati.

3. Prepare different manifest files for executing Recreate deployment strategy.

`deployment-recreate.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: spring-petclinic-rest
  name: spring-petclinic-rest
  namespace: default
spec:
  replicas: 4
  selector:
    matchLabels:
      app: spring-petclinic-rest
  strategy: 
    type: Recreate
  template:
    metadata:
      labels:
        app: spring-petclinic-rest
    spec:
      containers:
      - image: docker.io/springcommunity/spring-petclinic-rest:3.2.1
        name: spring-petclinic-rest
```

4. What do you think are the benefits of using Kubernetes manifest files? Recall your experience in deploying the app manually and compare it to your experience when deploying the same app by applying the manifest files (i.e., invoking kubectl apply -f command) to the cluster.

- Kelebihan menggunakan manifest files adalah:

1. Lebih cepat dan mudah direproduksi
2. Konfigurasi infrastruktur aplikasi tersimpan dalam bentuk file kode (.yaml). Sehingga riwayat perubahan infrastruktur dapat dilacak dengan mudah dan direview. Dan juga mudah untuk di rollback jika terjadi kesalahan konfigurasi.
3. Pendekatan secara deklaratif. Sebelumnya, kita memberitahu per langkah. Dengan menggunakan manifest, kita hanya mendefinisikan kondisi akhir yang kita inginkan.





