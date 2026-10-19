Welcome to the Newspaper wiki!
<?php
session_start();
date_default_timezone_set('Africa/Kigali');

/* S NEWS - ONE FILE PHP NEWSPAPER WEBSITE
   Put this file in XAMPP: htdocs/snews/index.php
   Default admin: admin / admin123
*/

$host='127.0.0.1'; $user='root'; $pass=''; $db='s_news';

try{
 $pdo=new PDO("mysql:host=$host;charset=utf8mb4",$user,$pass,[PDO::ATTR_ERRMODE=>PDO::ERRMODE_EXCEPTION,PDO::ATTR_DEFAULT_FETCH_MODE=>PDO::FETCH_ASSOC]);
 $pdo->exec("CREATE DATABASE IF NOT EXISTS `$db` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");
 $pdo->exec("USE `$db`");
 $pdo->exec("CREATE TABLE IF NOT EXISTS admins(id INT AUTO_INCREMENT PRIMARY KEY,username VARCHAR(100) UNIQUE,password VARCHAR(255),created_at DATETIME)");
 $pdo->exec("CREATE TABLE IF NOT EXISTS posts(id INT AUTO_INCREMENT PRIMARY KEY,title VARCHAR(255),category VARCHAR(100),excerpt TEXT,content LONGTEXT,image VARCHAR(255),author VARCHAR(150),created_at DATETIME,updated_at DATETIME NULL)");
 $pdo->exec("CREATE TABLE IF NOT EXISTS comments(id INT AUTO_INCREMENT PRIMARY KEY,post_id INT,name VARCHAR(100),email VARCHAR(190),comment TEXT,created_at DATETIME,FOREIGN KEY(post_id) REFERENCES posts(id) ON DELETE CASCADE)");
 $pdo->exec("CREATE TABLE IF NOT EXISTS ads(id INT AUTO_INCREMENT PRIMARY KEY,title VARCHAR(255),image VARCHAR(255),link VARCHAR(500),active TINYINT(1) DEFAULT 1,created_at DATETIME)");
 $pdo->exec("CREATE TABLE IF NOT EXISTS settings(id INT PRIMARY KEY,site_name VARCHAR(150),tagline VARCHAR(255),logo VARCHAR(255),updated_at DATETIME)");
 if(!(int)$pdo->query("SELECT COUNT(*) FROM admins")->fetchColumn()){
  $s=$pdo->prepare("INSERT INTO admins(username,password,created_at) VALUES(?,?,?)");
  $s->execute(['admin',password_hash('admin123',PASSWORD_DEFAULT),date('Y-m-d H:i:s')]);
 }
 if(!(int)$pdo->query("SELECT COUNT(*) FROM settings")->fetchColumn()){
  $s=$pdo->prepare("INSERT INTO settings VALUES(1,?,?,?,?)");
  $s->execute(['S NEWS','Your trusted source of news','',date('Y-m-d H:i:s')]);
 }
}catch(PDOException $e){die("Database error: ".htmlspecialchars($e->getMessage()));}

function h($v){return htmlspecialchars((string)$v,ENT_QUOTES,'UTF-8');}
function admin(){return !empty($_SESSION['admin']);}
function go($u='index.php'){header("Location: $u");exit;}
function up($field){
 if(empty($_FILES[$field]['name'])||$_FILES[$field]['error']!==UPLOAD_ERR_OK)return '';
 $ok=['jpg','jpeg','png','gif','webp'];$ext=strtolower(pathinfo($_FILES[$field]['name'],PATHINFO_EXTENSION));
 if(!in_array($ext,$ok)||$_FILES[$field]['size']>8*1024*1024)return '';
 if(!is_dir(__DIR__.'/uploads'))mkdir(__DIR__.'/uploads',0775,true);
 $f='uploads/'.uniqid('snews_',true).'.'.$ext;
 return move_uploaded_file($_FILES[$field]['tmp_name'],__DIR__.'/'.$f)?$f:'';
}
function rmfile($f){if($f&&is_file(__DIR__.'/'.$f))@unlink(__DIR__.'/'.$f);}

if(isset($_GET['logout'])){unset($_SESSION['admin']);go();}
$loginError='';
if(isset($_POST['login'])){
 $s=$pdo->prepare("SELECT * FROM admins WHERE username=?");$s->execute([trim($_POST['username']??'')]);$a=$s->fetch();
 if($a&&password_verify($_POST['password']??'',$a['password'])){$_SESSION['admin']=$a['id'];go('?admin=1');}
 $loginError='Invalid username or password.';
}

if(admin()){
 if(isset($_POST['settings'])){
  $s=$pdo->query("SELECT * FROM settings WHERE id=1")->fetch();$logo=up('logo')?:$s['logo'];
  $q=$pdo->prepare("UPDATE settings SET site_name=?,tagline=?,logo=?,updated_at=? WHERE id=1");
  $q->execute([trim($_POST['site_name']),trim($_POST['tagline']),$logo,date('Y-m-d H:i:s')]);go('?admin=1&ok=1');
 }
 if(isset($_POST['save_post'])){
  $id=(int)($_POST['post_id']??0);$img=up('image');
  if($id){
   $q=$pdo->prepare("SELECT * FROM posts WHERE id=?");$q->execute([$id]);$old=$q->fetch();$img=$img?:$old['image'];
   $q=$pdo->prepare("UPDATE posts SET title=?,category=?,excerpt=?,content=?,image=?,author=?,updated_at=? WHERE id=?");
   $q->execute([trim($_POST['title']),trim($_POST['category']),trim($_POST['excerpt']),trim($_POST['content']),$img,trim($_POST['author']),date('Y-m-d H:i:s'),$id]);
  }else{
   $q=$pdo->prepare("INSERT INTO posts(title,category,excerpt,content,image,author,created_at) VALUES(?,?,?,?,?,?,?)");
   $q->execute([trim($_POST['title']),trim($_POST['category']),trim($_POST['excerpt']),trim($_POST['content']),$img,trim($_POST['author']),date('Y-m-d H:i:s')]);
  }go('?admin=1');
 }
 if(isset($_GET['delpost'])){
  $q=$pdo->prepare("SELECT image FROM posts WHERE id=?");$q->execute([(int)$_GET['delpost']]);$x=$q->fetch();if($x)rmfile($x['image']);
  $q=$pdo->prepare("DELETE FROM posts WHERE id=?");$q->execute([(int)$_GET['delpost']]);go('?admin=1');
 }
 if(isset($_POST['save_ad'])){
  $id=(int)($_POST['ad_id']??0);$img=up('ad_image');
  if($id){$q=$pdo->prepare("SELECT * FROM ads WHERE id=?");$q->execute([$id]);$old=$q->fetch();$img=$img?:$old['image'];
   $q=$pdo->prepare("UPDATE ads SET title=?,image=?,link=?,active=? WHERE id=?");$q->execute([trim($_POST['ad_title']),$img,trim($_POST['ad_link']),isset($_POST['active'])?1:0,$id]);
  }else{$q=$pdo->prepare("INSERT INTO ads(title,image,link,active,created_at) VALUES(?,?,?,?,?)");$q->execute([trim($_POST['ad_title']),$img,trim($_POST['ad_link']),1,date('Y-m-d H:i:s')]);}
  go('?admin=1');
 }
 if(isset($_GET['delad'])){
  $q=$pdo->prepare("SELECT image FROM ads WHERE id=?");$q->execute([(int)$_GET['delad']]);$x=$q->fetch();if($x)rmfile($x['image']);
  $q=$pdo->prepare("DELETE FROM ads WHERE id=?");$q->execute([(int)$_GET['delad']]);go('?admin=1');
 }
 if(isset($_GET['delcomment'])){$q=$pdo->prepare("DELETE FROM comments WHERE id=?");$q->execute([(int)$_GET['delcomment']]);go('?admin=1');}
 if(isset($_POST['password_change'])){
  $q=$pdo->prepare("SELECT password FROM admins WHERE id=?");$q->execute([$_SESSION['admin']]);$a=$q->fetch();
  if($a&&password_verify($_POST['current'], $a['password'])&&strlen($_POST['new'])>=6){
   $q=$pdo->prepare("UPDATE admins SET password=? WHERE id=?");$q->execute([password_hash($_POST['new'],PASSWORD_DEFAULT),$_SESSION['admin']]);
  }go('?admin=1');
 }
}

if(isset($_POST['comment'])){
 $id=(int)$_POST['post_id'];if(trim($_POST['name'])&&trim($_POST['comment'])){
  $q=$pdo->prepare("INSERT INTO comments(post_id,name,email,comment,created_at) VALUES(?,?,?,?,?)");
  $q->execute([$id,trim($_POST['name']),trim($_POST['email']),trim($_POST['comment']),date('Y-m-d H:i:s')]);
 }go('?post='.$id.'#comments');
}

$set=$pdo->query("SELECT * FROM settings WHERE id=1")->fetch();$site=$set['site_name'];$tag=$set['tagline'];
$postId=(int)($_GET['post']??0);$post=null;
if($postId){$q=$pdo->prepare("SELECT * FROM posts WHERE id=?");$q->execute([$postId]);$post=$q->fetch();}
$posts=$pdo->query("SELECT * FROM posts ORDER BY created_at DESC")->fetchAll();
$ads=$pdo->query("SELECT * FROM ads WHERE active=1 ORDER BY id DESC")->fetchAll();

$editPost=null;$editAd=null;$comments=[];
if(admin()){
 if(isset($_GET['edit'])){$q=$pdo->prepare("SELECT * FROM posts WHERE id=?");$q->execute([(int)$_GET['edit']]);$editPost=$q->fetch();}
 if(isset($_GET['editad'])){$q=$pdo->prepare("SELECT * FROM ads WHERE id=?");$q->execute([(int)$_GET['editad']]);$editAd=$q->fetch();}
 $comments=$pdo->query("SELECT c.*,p.title post_title FROM comments c LEFT JOIN posts p ON p.id=c.post_id ORDER BY c.created_at DESC")->fetchAll();
}
if($post){$q=$pdo->prepare("SELECT * FROM comments WHERE post_id=? ORDER BY created_at DESC");$q->execute([$postId]);$postComments=$q->fetchAll();}
?>
<!doctype html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title><?=h($site)?></title><style>
*{box-sizing:border-box}body{margin:0;font-family:Arial,sans-serif;background:#f1f1f1;color:#171717}a{text-decoration:none;color:inherit}.wrap{width:min(1180px,94%);margin:auto}
.top{background:#111;color:#fff;padding:7px 0;font-size:12px}.head{background:#fff;border-bottom:4px solid #c99a2e}.headin{display:flex;justify-content:space-between;align-items:center;padding:18px 0}.brand{display:flex;align-items:center;gap:12px}.logo{width:72px;height:72px;border:3px solid #c99a2e;border-radius:50%;display:flex;align-items:center;justify-content:center;background:#111;color:#d5a63b;font-size:44px;font-weight:900;overflow:hidden}.logo img{width:100%;height:100%;object-fit:cover}.brand h1{margin:0;font-size:34px;letter-spacing:2px}.brand p{margin:4px 0;color:#777}.adbar{background:#191919;padding:10px 0}.adtitle{color:#d5a63b;font-size:11px;font-weight:bold;margin-bottom:6px}.ads{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}.ad{height:70px;background:#292929;border:1px solid #555;color:#fff;display:flex;align-items:center;justify-content:center;overflow:hidden}.ad img{width:100%;height:100%;object-fit:cover}.nav{background:#c99a2e}.navin{display:flex;overflow:auto}.nav a{padding:12px 15px;font-weight:bold;white-space:nowrap}.nav a:hover{background:#111;color:#fff}.break{background:#111;color:#fff;border-left:6px solid #c99a2e;padding:11px;margin:18px 0}.layout{display:grid;grid-template-columns:2.1fr 1fr;gap:20px}.posts{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}.card,.article,.side,.admincard{background:#fff;border:1px solid #ddd;box-shadow:0 2px 8px #0001}.card{overflow:hidden}.photo{height:200px;background:#ddd}.photo img{width:100%;height:100%;object-fit:cover}.noimg{height:100%;display:flex;align-items:center;justify-content:center;font-size:55px;color:#bbb;font-weight:bold}.body{padding:15px}.cat{color:#a6760c;font-size:11px;font-weight:bold;text-transform:uppercase}.title{font-size:20px;line-height:1.2;margin:7px 0}.excerpt{color:#666;line-height:1.5;font-size:14px}.meta{font-size:12px;color:#888;border-top:1px solid #eee;padding-top:9px;margin-top:10px}.btn{display:inline-block;background:#111;color:#fff;padding:10px 14px;border:0;cursor:pointer;font-weight:bold;margin-top:10px}.gold{background:#c99a2e;color:#111}.red{background:#a71919}.side{padding:15px;margin-bottom:18px}.side h3,.section{border-left:6px solid #c99a2e;padding-left:10px}.adbig{height:150px;background:#eee;display:flex;align-items:center;justify-content:center;overflow:hidden}.adbig img{width:100%;height:100%;object-fit:cover}.article{padding:25px}.article h1{font-size:35px;margin:7px 0}.hero{width:100%;max-height:520px;object-fit:cover;margin:15px 0}.content{font-size:17px;line-height:1.8;white-space:pre-wrap}.comment{border-top:1px solid #ddd;padding:12px 0}.comment small{color:#888}.form{background:#f8f8f8;border:1px solid #ddd;padding:15px;margin-top:15px}input,textarea{width:100%;padding:11px;border:1px solid #ccc;margin:5px 0 10px;font:inherit}textarea{min-height:120px}footer{background:#111;color:#ddd;padding:25px 0;margin-top:35px}.adminbg{background:#eee;min-height:100vh;padding:25px 0}.adminnav{background:#111;color:#fff;padding:15px;display:flex;justify-content:space-between;margin-bottom:20px}.grid{display:grid;grid-template-columns:1fr 1fr;gap:20px}.admincard{padding:18px}.full{grid-column:1/-1}.table{overflow:auto}table{border-collapse:collapse;width:100%;background:#fff}th,td{padding:9px;border:1px solid #ddd;text-align:left;font-size:13px}th{background:#111;color:#fff}.login{min-height:100vh;background:#111;display:flex;align-items:center;justify-content:center;padding:20px}.loginbox{background:#fff;width:min(420px,100%);padding:28px;border-top:6px solid #c99a2e}.notice{background:#e7f7e9;border-left:4px solid #287b3b;padding:10px;margin-bottom:15px}
@media(max-width:800px){.layout,.grid{grid-template-columns:1fr}.posts{grid-template-columns:1fr}.ads{grid-template-columns:1fr}.ad{height:55px}.brand h1{font-size:27px}.logo{width:60px;height:60px}.article h1{font-size:27px}}
</style></head><body>
<?php if(isset($_GET['login'])): ?>
<div class="login"><div class="loginbox"><h1>S NEWS</h1><p>Admin Login</p><?php if($loginError):?><div class="notice"><?=$loginError?></div><?php endif;?>
<form method="post"><label>Username</label><input name="username" required><label>Password</label><input type="password" name="password" required><button class="btn gold" name="login" style="width:100%">LOGIN</button></form><small>Default: admin / admin123</small></div></div>
<?php elseif(isset($_GET['admin'])&&admin()): ?>
<div class="adminbg"><div class="wrap"><div class="adminnav"><b>S NEWS ADMIN PANEL</b><a href="?logout=1" style="color:white">Logout</a></div>
<?php if(isset($_GET['ok'])):?><div class="notice">Saved successfully.</div><?php endif;?>
<div class="grid">
<div class="admincard full"><h2>Logo & Header</h2><form method="post" enctype="multipart/form-data"><input name="site_name" value="<?=h($set['site_name'])?>" placeholder="News name" required><input name="tagline" value="<?=h($set['tagline'])?>" placeholder="Tagline"><input type="file" name="logo" accept="image/*"><button name="settings" class="btn gold">SAVE HEADER</button></form></div>
<div class="admincard"><h2><?=$editPost?'Edit Post':'New Post'?></h2><form method="post" enctype="multipart/form-data"><input type="hidden" name="post_id" value="<?=h($editPost['id']??0)?>"><input name="title" value="<?=h($editPost['title']??'')?>" placeholder="Title" required><input name="category" value="<?=h($editPost['category']??'General')?>" placeholder="Category"><input name="author" value="<?=h($editPost['author']??'S News')?>" placeholder="Author"><textarea name="excerpt" placeholder="Short description"><?=h($editPost['excerpt']??'')?></textarea><textarea name="content" placeholder="Full article" required><?=h($editPost['content']??'')?></textarea><input type="file" name="image" accept="image/*"><button name="save_post" class="btn gold"><?=$editPost?'UPDATE':'PUBLISH'?> POST</button></form></div>
<div class="admincard"><h2><?=$editAd?'Edit Ad':'New Advertisement'?></h2><form method="post" enctype="multipart/form-data"><input type="hidden" name="ad_id" value="<?=h($editAd['id']??0)?>"><input name="ad_title" value="<?=h($editAd['title']??'')?>" placeholder="Advertisement title" required><input type="file" name="ad_image" accept="image/*"><input name="ad_link" value="<?=h($editAd['link']??'')?>" placeholder="https://example.com"><label><input type="checkbox" name="active" value="1" <?=(!$editAd||$editAd['active'])?'checked':''?>> Active</label><br><button name="save_ad" class="btn gold"><?=$editAd?'UPDATE':'PUBLISH'?> AD</button></form></div>
<div class="admincard full"><h2>Posts</h2><div class="table"><table><tr><th>Title</th><th>Uploaded</th><th>Action</th></tr><?php foreach($posts as $p):?><tr><td><?=h($p['title'])?></td><td><?=h(date('d M Y H:i',strtotime($p['created_at'])))?></td><td><a class="btn" href="?admin=1&edit=<?=$p['id']?>">Edit</a> <a class="btn red" href="?admin=1&delpost=<?=$p['id']?>" onclick="return confirm('Delete?')">Delete</a></td></tr><?php endforeach;?></table></div></div>
<div class="admincard full"><h2>Advertisements</h2><div class="table"><table><tr><th>Title</th><th>Active</th><th>Action</th></tr><?php foreach($pdo->query("SELECT * FROM ads ORDER BY id DESC") as $a):?><tr><td><?=h($a['title'])?></td><td><?=$a['active']?'Yes':'No'?></td><td><a class="btn" href="?admin=1&editad=<?=$a['id']?>">Edit</a> <a class="btn red" href="?admin=1&delad=<?=$a['id']?>" onclick="return confirm('Delete?')">Delete</a></td></tr><?php endforeach;?></table></div></div>
<div class="admincard full"><h2>Comments</h2><div class="table"><table><tr><th>Name</th><th>Comment</th><th>Post</th><th>Time</th><th>Action</th></tr><?php foreach($comments as $c):?><tr><td><?=h($c['name'])?></td><td><?=h($c['comment'])?></td><td><?=h($c['post_title'])?></td><td><?=h(date('d M Y H:i',strtotime($c['created_at'])))?></td><td><a class="btn red" href="?admin=1&delcomment=<?=$c['id']?>" onclick="return confirm('Delete?')">Delete</a></td></tr><?php endforeach;?></table></div></div>
<div class="admincard"><h2>Change Password</h2><form method="post"><input type="password" name="current" placeholder="Current password" required><input type="password" name="new" placeholder="New password" required><button name="password_change" class="btn gold">CHANGE PASSWORD</button></form></div>
</div></div></div>
<?php else: ?>
<div class="top"><div class="wrap">S NEWS • <?=date('l, d F Y')?></div></div>
<header class="head"><div class="wrap headin"><div class="brand"><div class="logo"><?php if($set['logo']):?><img src="<?=h($set['logo'])?>"><?php else:?>S<?php endif;?></div><div><h1><?=h($site)?></h1><p><?=h($tag)?></p></div></div><a class="btn" href="?login=1">ADMIN</a></div></header>
<section class="adbar"><div class="wrap"><div class="adtitle">ADVERTISEMENT</div><div class="ads"><?php if($ads): foreach(array_slice($ads,0,3) as $a):?><a class="ad" href="<?=h($a['link']?:'#')?>" target="_blank"><?php if($a['image']):?><img src="<?=h($a['image'])?>"><?php else:?><?=h($a['title'])?><?php endif;?></a><?php endforeach; else:?><div class="ad">YOUR AD HERE</div><div class="ad">YOUR AD HERE</div><div class="ad">YOUR AD HERE</div><?php endif;?></div></div></section>
<nav class="nav"><div class="wrap navin"><a href="index.php">HOME</a><a href="index.php">LATEST</a><a href="index.php">POLITICS</a><a href="index.php">BUSINESS</a><a href="index.php">SPORTS</a><a href="index.php">ENTERTAINMENT</a><a href="index.php">TECHNOLOGY</a></div></nav>
<main class="wrap"><div class="break"><b>NEWS</b> — Latest stories from S News</div>
<?php if($post):?>
<article class="article"><div class="cat"><?=h($post['category'])?></div><h1><?=h($post['title'])?></h1><div class="meta">By <b><?=h($post['author'])?></b> • Uploaded <?=h(date('d M Y, H:i',strtotime($post['created_at'])))?><?php if($post['updated_at']):?> • Updated <?=h(date('d M Y, H:i',strtotime($post['updated_at'])))?><?php endif;?></div><?php if($post['image']):?><img class="hero" src="<?=h($post['image'])?>"><?php endif;?><div class="content"><?=h($post['content'])?></div>
<div id="comments"><h2 class="section">Comments (<?=count($postComments)?>)</h2><?php foreach($postComments as $c):?><div class="comment"><b><?=h($c['name'])?></b> <small><?=h(date('d M Y, H:i',strtotime($c['created_at'])))?></small><p><?=nl2br(h($c['comment']))?></p></div><?php endforeach;?><div class="form"><h3>Leave a Comment</h3><form method="post"><input type="hidden" name="post_id" value="<?=$post['id']?>"><input name="name" placeholder="Your name" required><input name="email" type="email" placeholder="Email (optional)"><textarea name="comment" placeholder="Your comment" required></textarea><button name="comment" class="btn 
   gold">POST COMMENT</button></form></div></div></article>
<?php else:?>
<div class="layout"><section><h2 class="section">Latest News</h2><div class="posts"><?php foreach($posts as $p):?><article class="card"><div class="photo"><?php if($p['image']):?><img src="<?=h($p['image'])?>"><?php else:?><div class="noimg">S</div><?php endif;?></div><div class="body"><div class="cat"><?=h($p['category'])?></div><h2 class="title"><?=h($p['title'])?></h2><div class="excerpt"><?=h($p['excerpt'])?></div><div class="meta">By <?=h($p['author'])?> • <?=h(date('d M Y, H:i',strtotime($p['created_at'])))?></div><a class="btn" href="?post=<?=$p['id']?>">READ FULL STORY</a></div></article><?php endforeach;?><?php if(!$posts):?><article class="card" style="padding:25px"><h2>No news published yet.</h2><p>Use the Admin Panel to publish your first story.</p></article><?php endif;?></div></section>
<aside><?php foreach($ads as $a):?><div class="side"><h3>ADVERTISEMENT</h3><a href="<?=h($a['link']?:'#')?>" target="_blank"><div class="adbig"><?php if($a['image']):?><img src="<?=h($a['image'])?>"><?php else:?><?=h($a['title'])?><?php endif;?></div></a></div><?php endforeach;?><div class="side"><h3>ABOUT <?=h($site)?></h3><p><?=h($tag)?></p></div></aside></div><?php endif;?></main>
<footer><div class="wrap"><b><?=h($site)?></b><p><?=h($tag)?></p><small>© <?=date('Y')?> <?=h($site)?>. All rights reserved.</small></div></footer>
<?php endif;?></body></html>