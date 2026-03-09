<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>YouTube 3.0</title>

<style>

body{
margin:0;
font-family:Arial;
background:#0f0f0f;
color:white;
}

.header{
display:flex;
gap:10px;
padding:10px;
background:#202020;
align-items:center;
}

.logo{
font-size:22px;
color:red;
font-weight:bold;
}

input,button{
padding:6px;
}

.sidebar{
position:fixed;
top:50px;
left:0;
width:200px;
height:100%;
background:#181818;
padding:10px;
}

.sidebar div{
padding:10px;
cursor:pointer;
}

.content{
margin-left:210px;
padding:20px;
display:grid;
grid-template-columns:repeat(auto-fill,minmax(300px,1fr));
gap:20px;
}

.video{
background:#202020;
padding:10px;
border-radius:10px;
}

video,iframe{
width:100%;
height:200px;
}

.comments{
font-size:13px;
margin-top:5px;
}

.channel{
font-size:12px;
color:#aaa;
cursor:pointer;
}

</style>
</head>

<body>

<div class="header">

<div class="logo">YouTube 3.0</div>

<input id="loginName" placeholder="логин">
<button onclick="login()">Войти</button>

<input type="file" id="upload" accept="video/*">

</div>

<div class="sidebar">

<div onclick="showHome()">🏠 Главная</div>
<div onclick="showChannel()">🎬 Мой канал</div>

</div>

<div class="content" id="videos"></div>

<script>

let user=localStorage.getItem("user") || "";

let videos=JSON.parse(localStorage.getItem("videos")||"[]");

const videosDiv=document.getElementById("videos");

function save(){
localStorage.setItem("videos",JSON.stringify(videos));
}

function login(){

let name=document.getElementById("loginName").value;

if(!name)return;

user=name;

localStorage.setItem("user",name);

alert("Вы вош
