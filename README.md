# Demo Manifest Kubernetes

Kumpulan manifest YAML untuk demo enam pola dasar Kubernetes:

| # | Demo | Folder | Isi |
|---|------|--------|-----|
| 1 | Pod | `01-pod/` | ConfigMap template halaman + Pod (halaman menampilkan nama Pod) |
| 2 | Deployment + Service ClusterIP | `02-deployment-clusterip/` | ConfigMap template + Deployment (2 replika) + Service ClusterIP; tiap Pod menampilkan namanya |
| 3 | Deployment + Service NodePort | `03-deployment-nodeport/` | ConfigMap template + Deployment (2 replika) + Service NodePort (`30080`); untuk uji load balancing |
| 4 | ConfigMap + Deployment + Service | `04-deployment-configmap-service/` | ConfigMap template + Deployment (2 replika) + Service ClusterIP |
| 5 | ConfigMap + Secret + Deployment + Service | `05-deployment-secret-service/` | ConfigMap nginx + Secret (2 cara pengisian) + Deployment (2 replika) + Service ClusterIP |
| 6 | PV + PVC + Deployment + Service | `06-deployment-pv-pvc-service/` | PV + PVC + Deployment (1 replika) + Service ClusterIP |

Semua resource dibuat di namespace `default` dan memakai label `app: <nama-demo>`.
Image yang dipakai: `nginx:1.27-alpine` dan `busybox:1.36` (initContainer demo 6 dan Pod uji load balancing).

## Cara nginx membaca nama Pod

Pada demo 1-5, container nginx membaca identitas Pod-nya sendiri lewat **Downward API**:

```yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
```

Variabel lain yang ikut diisi: `POD_NAMESPACE` (`metadata.namespace`), `POD_IP` (`status.podIP`), dan `NODE_NAME` (`spec.nodeName`).

Nilai tersebut dimasukkan ke template `index.html.template` di ConfigMap oleh script entrypoint resmi image nginx (`envsubst`) saat container start, lalu ditulis ke `/usr/share/nginx/html/index.html` (diatur lewat env `NGINX_ENVSUBST_OUTPUT_DIR`). Hasilnya, setiap Pod menampilkan namanya sendiri di halaman web.

Demo 6 sengaja tidak memakai pola ini karena halaman web-nya dibuat sekali dan disimpan di PV untuk mendemonstrasikan persistensi data.

## Prasyarat

- Cluster Kubernetes yang sudah berjalan (minikube, kind, k3s, Docker Desktop, atau cluster lain).
- `kubectl` yang sudah terhubung ke cluster tersebut.
- Akses internet ke Docker Hub saat image pertama kali di-pull.

## Struktur folder

```text
.
├── README.md
├── 01-pod/
│   ├── 01-configmap.yaml
│   └── 02-pod.yaml
├── 02-deployment-clusterip/
│   ├── 01-configmap.yaml
│   ├── 02-deployment.yaml
│   └── 03-service.yaml
├── 03-deployment-nodeport/
│   ├── 01-configmap.yaml
│   ├── 02-deployment.yaml
│   └── 03-service.yaml
├── 04-deployment-configmap-service/
│   ├── 01-configmap.yaml
│   ├── 02-deployment.yaml
│   └── 03-service.yaml
├── 05-deployment-secret-service/
│   ├── 01-configmap.yaml
│   ├── 02-secret.yaml
│   ├── 03-deployment.yaml
│   └── 04-service.yaml
└── 06-deployment-pv-pvc-service/
    ├── 01-pv.yaml
    ├── 02-pvc.yaml
    ├── 03-deployment.yaml
    └── 04-service.yaml
```

Prefix angka pada nama file memastikan urutan pembuatan resource saat menjalankan `kubectl apply -f <folder>/`.

---

## 1. Pod

```bash
kubectl apply -f 01-pod/
kubectl get pod demo-pod -w
```

Tunggu sampai `STATUS` bernilai `Running` dan `READY` bernilai `1/1`. Di terminal lain:

```bash
kubectl port-forward pod/demo-pod 8080:80
# buka http://localhost:8080 atau jalankan:
curl -s http://localhost:8080 | grep -o 'demo-pod'
```

Halaman menampilkan **"Halo dari Pod: demo-pod"** beserta namespace, Pod IP, dan nama node. Pod ini berdiri sendiri tanpa controller; jika dihapus, Pod tidak akan dibuat ulang otomatis.

---

## 2. Deployment + Service ClusterIP

```bash
kubectl apply -f 02-deployment-clusterip/
kubectl get deployment,service,pod -l app=demo-clusterip -o wide

kubectl port-forward svc/demo-clusterip 8080:80
curl -s http://localhost:8080 | grep -o 'demo-clusterip-[a-z0-9-]*' | head -n 1
```

Halaman menampilkan nama Pod yang sedang melayani request. `kubectl port-forward svc/...` memilih satu Pod untuk sesi port-forward tersebut, jadi hasilnya bisa tetap sama selama port-forward yang sama dipakai.

Untuk menguji load balancing lewat Service `ClusterIP` dari dalam cluster, jalankan Pod sementara:

```bash
kubectl run load-test --rm -i --restart=Never --image=busybox:1.36 -- \
  sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://demo-clusterip | grep -o "demo-clusterip-[a-z0-9-]*" | head -n 1; done'
```

Setiap `wget` membuka koneksi baru sehingga backend bisa berganti-ganti antara kedua Pod.

Yang bisa dicoba:

- **Self-healing:** `kubectl delete pod -l app=demo-clusterip`, lalu lihat Deployment membuat Pod baru.
- **Scaling:** `kubectl scale deployment demo-clusterip --replicas=4`, lalu cek dengan `kubectl get pod -l app=demo-clusterip`.
- **Akses dari dalam cluster:** Service `ClusterIP` hanya bisa diakses dari dalam cluster. `kubectl port-forward` di atas dipakai untuk mengaksesnya dari laptop.

---

## 3. Deployment + Service NodePort (uji load balancing)

```bash
kubectl apply -f 03-deployment-nodeport/
kubectl get deployment,service,pod -l app=demo-nodeport -o wide
kubectl get endpoints demo-nodeport

# lihat IP node
kubectl get nodes -o wide
```

`kubectl get endpoints demo-nodeport` akan menunjukkan dua backend Pod. Akses dari luar cluster:

```bash
curl http://<IP-NODE>:30080
```

- Di **minikube**, gunakan `minikube service demo-nodeport --url`.
- Di **kind**, NodePort tidak otomatis terbuka ke host. Gunakan tes in-cluster di bawah atau tambahkan `extraPortMappings` saat membuat cluster.
- Jika port `30080` sudah dipakai Service lain, ganti nilai `nodePort` di `03-deployment-nodeport/03-service.yaml` dengan port lain di rentang `30000-32767`.

### Melihat backend berganti-ganti

Jalankan `curl` berulang ke endpoint NodePort (setiap `curl` membuka koneksi TCP baru):

```bash
for i in $(seq 1 10); do
  curl -s http://<IP-NODE>:30080 | grep -o 'demo-nodeport-[a-z0-9-]*' | head -n 1
done
```

Contoh output:

```text
demo-nodeport-7c9d8f6b5d-abcde
demo-nodeport-7c9d8f6b5d-fghij
demo-nodeport-7c9d8f6b5d-abcde
demo-nodeport-7c9d8f6b5d-fghij
...
```

Nama Pod yang muncul bisa dicocokkan dengan `kubectl get pods -l app=demo-nodeport`.

Kalau NodePort tidak bisa diakses langsung dari laptop (mis. kind), uji lewat Service dari dalam cluster:

```bash
kubectl run load-test --rm -i --restart=Never --image=busybox:1.36 -- \
  sh -c 'for i in 1 2 3 4 5 6 7 8; do wget -qO- http://demo-nodeport | grep -o "demo-nodeport-[a-z0-9-]*" | head -n 1; done'
```

Catatan:

- kube-proxy memilih backend per koneksi baru. Di mode **iptables** pilihannya acak (bisa muncul Pod yang sama beberapa kali), di mode **IPVS** biasanya bergiliran. Jadi hasilnya **berubah-ubah**, bukan dijamin selalu selang-seling.
- `kubectl port-forward svc/demo-nodeport 8080:80` **tidak cocok** untuk melihat pergantian backend: port-forward terikat ke satu Pod selama sesi. Gunakan NodePort langsung atau tes in-cluster di atas.
- Browser bisa memakai koneksi keep-alive sehingga terlihat selalu dapat Pod yang sama. Gunakan `curl` loop, hard reload, atau private window.

---

## 4. ConfigMap + Deployment + Service

```bash
kubectl apply -f 04-deployment-configmap-service/
kubectl get configmap demo-config
kubectl get pod -l app=demo-config

kubectl port-forward svc/demo-config 8080:80
curl -s http://localhost:8080 | grep -o 'demo-config-[a-z0-9-]*' | head -n 1
```

Halaman yang tampil berisi **"Halo dari Pod: demo-config-..."** dan teks bahwa halaman berasal dari ConfigMap `demo-config`. Template `index.html.template` dari ConfigMap di-render oleh entrypoint nginx dengan `envsubst`, memakai env `POD_NAME` dari Downward API.

Mencoba mengubah konfigurasi:

```bash
kubectl edit configmap demo-config
# ubah isi data.index.html.template, lalu simpan

kubectl rollout restart deployment/demo-config
kubectl rollout status deployment/demo-config
```

Setelah itu jalankan ulang `curl` (port-forward tetap bisa dipakai). `rollout restart` diperlukan karena halaman di-render saat container start.

---

## 5. ConfigMap + Secret + Deployment + Service

Demo ini memisahkan konfigurasi nginx (tidak sensitif) ke ConfigMap dan kredensial ke Secret.

```bash
kubectl apply -f 05-deployment-secret-service/
kubectl get configmap demo-nginx-config
kubectl get secret demo-secret
kubectl get pod -l app=demo-secret

kubectl port-forward svc/demo-secret 8080:80
```

Di terminal lain:

```bash
# tanpa kredensial -> 401 Unauthorized
curl -i http://localhost:8080/

# dengan kredensial -> 200 OK, halaman menampilkan nama Pod
curl -i -u admin:demo123 http://localhost:8080/
curl -s -u admin:demo123 http://localhost:8080/ | grep -o 'demo-secret-[a-z0-9-]*' | head -n 1
```

Kredensial demo: **`admin` / `demo123`**.

### Pembagian resource

- **`01-configmap.yaml`** (`ConfigMap` `demo-nginx-config`) menyimpan data non-sensitif:
  - `default.conf`: konfigurasi nginx yang mengaktifkan Basic Auth di `/` dan membuka `/healthz` tanpa auth untuk probe; di-mount ke `/etc/nginx/conf.d/default.conf`.
  - `index.html.template`: template halaman yang menampilkan nama Pod; di-render `envsubst` ke `/usr/share/nginx/html/index.html`.
- **`02-secret.yaml`** (`Secret` `demo-secret`) menyimpan kredensial dan menunjukkan **dua cara mengisi Secret**:
  1. **`data` — base64 langsung.** Key `username` dan `password` ditulis dalam bentuk base64:
     - `username: YWRtaW4=` (isi asli: `admin`, dari `printf 'admin' | base64`)
     - `password: ZGVtbzEyMw==` (isi asli: `demo123`, dari `printf 'demo123' | base64`)
  2. **`stringData` — teks biasa/manual.** Key `htpasswd` ditulis sebagai teks biasa berisi hash APR1 untuk Basic Auth nginx; Kubernetes otomatis meng-encode-nya ke base64 saat Secret disimpan.
- **`03-deployment.yaml`**:
  - Mengisi env `POD_NAME`, `POD_NAMESPACE`, `POD_IP`, `NODE_NAME` dari Downward API.
  - Me-mount `default.conf` dan `index.html.template` dari ConfigMap; entrypoint nginx me-render halaman dengan nama Pod.
  - Me-mount key `htpasswd` dari Secret ke `/etc/nginx/auth/htpasswd`; file inilah yang dipakai nginx untuk memverifikasi login Basic Auth.
  - Meng-inject key `username` dan `password` dari Secret sebagai environment variable `DEMO_USERNAME` dan `DEMO_PASSWORD` (untuk menunjukkan bahwa hasil base64 di `data` juga bisa dibaca).

### Melihat hasil kedua cara pengisian

Setelah Secret dibuat, Kubernetes menggabungkan `data` dan `stringData` ke dalam field `data` (semuanya dalam base64). `stringData` tidak lagi ditampilkan saat Secret dibaca.

```bash
# Lihat semua key di Secret (semuanya sudah base64)
kubectl get secret demo-secret -o yaml

# Isi asli username & password (berasal dari field data/base64)
kubectl get secret demo-secret -o jsonpath='{.data.username}' | base64 -d; echo
kubectl get secret demo-secret -o jsonpath='{.data.password}' | base64 -d; echo

# Isi asli htpasswd (ditulis manual lewat stringData, otomatis jadi base64)
kubectl get secret demo-secret -o jsonpath='{.data.htpasswd}' | base64 -d

# Environment variable di Pod yang berasal dari key username & password
kubectl exec deployment/demo-secret -- printenv DEMO_USERNAME DEMO_PASSWORD
```

> **Catatan keamanan:** base64 bukan enkripsi. Kredensial di sini hanya untuk demo. Untuk produksi, gunakan enkripsi Secret at-rest, RBAC yang ketat, dan/atau external secret manager.
>
> Untuk mengganti password login, buat hash baru dengan `openssl passwd -apr1 'password-baru'`, ganti isi `htpasswd` di `stringData`, terapkan ulang Secret, lalu jalankan `kubectl rollout restart deployment/demo-secret` agar Pod memakai konfigurasi dan environment variable yang baru. Jika ingin `DEMO_PASSWORD` ikut berubah, perbarui juga nilai base64 `password` di `data`.

---

## 6. PV + PVC + Deployment + Service

```bash
kubectl apply -f 06-deployment-pv-pvc-service/
kubectl get pv demo-pv
kubectl get pvc demo-pvc
kubectl get pod -l app=demo-persistent
```

Pastikan PV `demo-pv` dan PVC `demo-pvc` berstatus `Bound`, lalu:

```bash
kubectl port-forward svc/demo-persistent 8080:80
curl http://localhost:8080
```

Halaman yang tampil berisi teks **"Halo dari PersistentVolume!"**.

Mencoba persistensi data:

```bash
# 1. Tulis file ke volume yang di-mount ke container nginx
kubectl exec deployment/demo-persistent -- sh -c \
  'echo "Data bertahan: $(date -u +%FT%TZ)" > /usr/share/nginx/html/bukti.txt'

# 2. Hapus Pod; Deployment akan membuat Pod baru
kubectl delete pod -l app=demo-persistent
kubectl wait --for=condition=Ready pod -l app=demo-persistent --timeout=120s

# 3. File masih ada karena tersimpan di PVC/PV
kubectl exec deployment/demo-persistent -- cat /usr/share/nginx/html/bukti.txt
```

Untuk melihat lewat HTTP, jalankan ulang `kubectl port-forward svc/demo-persistent 8080:80`, lalu `curl http://localhost:8080/bukti.txt`.

Detail demo:

- **PV `demo-pv`**: kapasitas `1Gi`, `ReadWriteOnce`, `storageClassName: manual`, reclaim policy `Retain`, dan `hostPath` ke `/tmp/demo-kubernetes-pv` di node.
- **PVC `demo-pvc`**: request `1Gi` dan diikat langsung ke `demo-pv` lewat `volumeName`.
- **initContainer**: membuat `/data/index.html` hanya jika belum ada, sehingga data yang sudah tersimpan tidak tertimpa saat Pod dibuat ulang.
- **Recreate + 1 replika**: volume `ReadWriteOnce` tidak boleh dipakai dua Pod sekaligus, jadi Pod lama dihentikan dulu sebelum Pod baru dibuat saat update.
- **Batasan hostPath**: `hostPath` hanya cocok untuk demo single-node (minikube/kind/Docker Desktop). Untuk cluster multi-node atau produksi, gunakan StorageClass dengan storage jaringan (mis. NFS, Ceph, EBS, atau disk lain yang didukung cluster).

---

## Membersihkan semua demo

```bash
# Demo 1-5
kubectl delete -f 01-pod/
kubectl delete -f 02-deployment-clusterip/
kubectl delete -f 03-deployment-nodeport/
kubectl delete -f 04-deployment-configmap-service/
kubectl delete -f 05-deployment-secret-service/

# Demo 6: hapus Service dan Deployment dulu, baru PVC dan PV
# (PVC menunggu Pod selesai sebelum benar-benar terhapus)
kubectl delete -f 06-deployment-pv-pvc-service/04-service.yaml
kubectl delete -f 06-deployment-pv-pvc-service/03-deployment.yaml
kubectl delete -f 06-deployment-pv-pvc-service/02-pvc.yaml
kubectl delete -f 06-deployment-pv-pvc-service/01-pv.yaml
```

Data di hostPath `/tmp/demo-kubernetes-pv` tetap tersisa di node meskipun objek PV/PVC sudah dihapus. Jika ingin mulai dari kondisi kosong, hapus direktori tersebut di node (contoh untuk minikube: `minikube ssh -- sudo rm -rf /tmp/demo-kubernetes-pv`).
