<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Profile</title>
  <style>
    body {
      background: #0f0f0f;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 30px;
    }
    /* Avatar */
    .avatar {
      width: 150px;
      border-radius: 50%;
      margin-bottom: 20px;
      border: 3px solid #fff;
      box-shadow: 0 0 15px rgba(255,255,255,0.3);
    }
    /* Gradient animated text */
    .gradient-text {
      font-size: 28px;
      font-weight: bold;
      background: linear-gradient(270deg, #ff6a00, #ee0979, #00c6ff, #0072ff, #ff6a00);
      background-size: 1000% 1000%;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: rainbow 10s ease infinite;
      margin: 15px 0 30px 0;
    }
    @keyframes rainbow {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    /* Skill icons */
    .icons img {
      max-width: 100%;
    }
  </style>
</head>
<body>

  <!-- Avatar -->
  <img src="b591b172-144c-4ca1-849a-d166afa00c04.png" alt="avatar" class="avatar">

  <!-- Gradient Text -->
  <h2 class="gradient-text">I'm just an apprentice coder • she/her</h2>

  <!-- Skill Icons -->
  <div class="icons">
    <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,nextjs,vue,nuxt,tailwind,bootstrap,php,laravel,java,spring,python,fastapi,django,cpp,cs,dotnet,nodejs,express,go,rust,kotlin,swift,ruby,rails,flutter,dart,androidstudio,apple,unity,unreal,blender,mysql,postgresql,mongodb,redis,firebase,supabase,sqlite,dynamodb,prisma,graphql,nginx,docker,kubernetes,jenkins,github,git,gitlab,bitbucket,vscode,visualstudio,eclipse,idea,figma,ps,ai,xd,notion,obsidian,ae,pr,discord,linux,windows,ubuntu,debian,arch,redhat&perline=12" alt="skills">
  </div>

</body>
</html>
