Welcome to the cookle-cookbook wiki!

Admin & password in lastpass

## 🌐 Important URLs

| Description | URL |
|-------------|-----|
| Main website | https://cookle-cookbook.onrender.com |
| MongoD | https://cloud.mongodb.com |
| Render Dashboard | https://dashboard.render.com |

---

## 📦 To see database: 
1. Go to cloud.mongodb.com     
2. Log in   
3. Click Browse Collection   
4. Find database "cookle-cookbook"   

---   

## 🛠️ To change admin password:
1. Upgrade to Starter tier temporarily (same as before)   
2. Go to Shell tab → Launch Shell   
3. Run these commands one by one:  
`python3`   
`from werkzeug.security import generate_password_hash`   
`print(generate_password_hash("your-new-password-here"))`   

4. Copy the output hash   
5. Go to MongoDB Atlas → Browse Collections → users → find your admin document → edit → paste hash into password field → Save   




