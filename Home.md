Выравнивание содержимого блока:

<body>
<div class="vyrovnyat">
  <div>первая строка<br>вторая строка</div>
</div>
</body>


.vyrovnyat {
  height: 150px; /* можно заменить на min-height */
  text-align: center;
  background: #fff5d7;
}
.vyrovnyat div {
  display: inline-block;
  vertical-align: middle;
  background: #9F9;
}
.vyrovnyat:before { 
  content: "";
  display: inline-block;
  min-height: inherit;
  height: 100%;
  vertical-align: middle;
} 