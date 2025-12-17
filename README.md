# project-ade-jahwa
project untuk data mahasiswa
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>SIAKAD Mahasiswa</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body{font-family:Arial,Helvetica,sans-serif;background:#f3f6ff;margin:0;padding:20px}
    h1{text-align:center}
    .card{background:#fff;border-radius:10px;padding:16px;box-shadow:0 4px 12px rgba(0,0,0,.1);max-width:1000px;margin:auto}
    input,button{padding:8px;border-radius:6px;border:1px solid #ccc}
    button{cursor:pointer}
    table{width:100%;border-collapse:collapse;margin-top:12px}
    th,td{border:1px solid #ddd;padding:8px}
    th{background:#eef2ff}
    .row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
    .aksi button{margin-right:4px}
    #app{display:none}
  </style>
</head>
<body>

<!-- LOGIN -->
<div id="login" class="card" style="max-width:400px">
  <h1>Login SIAKAD</h1>
  <input type="text" id="user" placeholder="Username" style="width:100%;margin-bottom:8px">
  <input type="password" id="pass" placeholder="Password" style="width:100%;margin-bottom:8px">
  <button onclick="login()" style="width:100%">Login</button>
</div>

<!-- APP -->
<div id="app">
  <div class="card">
    <h1>Data Mahasiswa</h1>

    <div class="row">
      <input type="text" id="nim" placeholder="NIM">
      <input type="text" id="nama" placeholder="Nama">
      <input type="text" id="prodi" placeholder="Prodi">
      <button onclick="tambah()">Simpan</button>
      <button onclick="sortNIMDesc()">Sort NIM ⬇</button>
      <button onclick="sortNamaDesc()">Sort Nama Z-A</button>
      <button onclick="logout()" style="background:#e53e3e;color:#fff">Logout</button>
    </div>

    <table>
      <thead>
        <tr>
          <th>No</th>
          <th>NIM</th>
          <th>Nama</th>
          <th>Prodi</th>
          <th>Aksi</th>
        </tr>
      </thead>
      <tbody id="tbody"></tbody>
    </table>
  </div>
</div>

<script>
  // LOGIN
  function login(){
    if(user.value==='admin' && pass.value==='12345'){
      loginDiv.style.display='none';
      app.style.display='block';
    }else{
      alert('Username atau Password salah');
    }
  }

  // LOGOUT
  function logout(){
    if(confirm('Yakin ingin logout?')){
      app.style.display='none';
      loginDiv.style.display='block';
      user.value='';
      pass.value='';
    }
  }

  const loginDiv = document.getElementById('login');

  let data=[];
  let editIndex=-1;

  function tambah(){
    if(!nim.value||!nama.value||!prodi.value){
      alert('Lengkapi data'); return;
    }

    if(editIndex===-1){
      data.push({nim:nim.value,nama:nama.value,prodi:prodi.value});
    }else{
      data[editIndex]={nim:nim.value,nama:nama.value,prodi:prodi.value};
      editIndex=-1;
    }
    reset(); tampil();
  }

  // BUBBLE SORT NIM DESC
  function sortNIMDesc(){
    for(let i=0;i<data.length-1;i++){
      for(let j=0;j<data.length-i-1;j++){
        if(Number(data[j].nim) < Number(data[j+1].nim)){
          let t=data[j]; data[j]=data[j+1]; data[j+1]=t;
        }
      }
    }
    tampil();
  }

  // BUBBLE SORT NAMA DESC
  function sortNamaDesc(){
    for(let i=0;i<data.length-1;i++){
      for(let j=0;j<data.length-i-1;j++){
        if(data[j].nama.toLowerCase() < data[j+1].nama.toLowerCase()){
          let t=data[j]; data[j]=data[j+1]; data[j+1]=t;
        }
      }
    }
    tampil();
  }

  function editData(i){
    nim.value=data[i].nim;
    nama.value=data[i].nama;
    prodi.value=data[i].prodi;
    editIndex=i;
  }

  function hapusData(i){
    if(confirm('Hapus data ini?')){
      data.splice(i,1);
      tampil();
    }
  }

  function reset(){
    nim.value=''; nama.value=''; prodi.value='';
  }

  function tampil(){
    tbody.innerHTML='';
    data.forEach((m,i)=>{
      tbody.innerHTML+=`
      <tr>
        <td>${i+1}</td>
        <td>${m.nim}</td>
        <td>${m.nama}</td>
        <td>${m.prodi}</td>
        <td class="aksi">
          <button onclick="editData(${i})">Edit</button>
          <button onclick="hapusData(${i})">Hapus</button>
        </td>
      </tr>`;
    });
  }
</script>
</body>
</html>

