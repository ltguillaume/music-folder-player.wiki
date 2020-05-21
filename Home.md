## Preparation
- In order to properly detect artist names, the preferred folder structure is  
`Artist - (Year) Album/Track - Title.ext`  
(i.e. filename should contain track title, direct parent folder should contain artist and album title, separator should be `-`)
- Tip: on a computer used for a party, get [OpenKiosk](http://openkiosk.mozdevgroup.com) and disable `Set inactive terminal` for a kiosk feeling and some additional security for the lock mode

## Quick test setup (2 mins)
1. Download and run [xampp](https://www.apachefriends.org) (portable)
2. Put the `music*.*` files into the folder `xampp/htdocs`
3. Create a folder `library` in `xampp/htdocs` with some music files, or a symlink called `library` to some folder with music files ([instructions for Windows](/ltGuillaume/MusicFolderPlayer/issues/18#issuecomment-493678739))
4. Go to `localhost/music.htm` in your browser 

## Installation on a server
1. Put `music*.*` into a folder on your web server
2. For online playlists, make sure the user (e.g. `http`) used by PHP has write permissions for the folder `music.pls` (or disable online playlists in `music.js`)
3. For the feature to download entire folders, install zip on your server
4. __v3__: Copy `music.ini.template` to `music.ini` and change the variable `root` to correspond with your music folder, relative to the folder with `music*.*`  
__v2__: Edit `music.php` so that the variable `$root` corresponds with your music folder, relative to the folder with `music*.*`  
_Or you could create a symbolic link called `library` to a folder elsewhere ([instructions for Windows](/ltGuillaume/MusicFolderPlayer/issues/18#issuecomment-493678739))_.
5. __v3__: Edit the variables in `music.ini` (copied from `music.ini.template`) to your liking  
__v2__: Edit the variables at the top of `music.js` to your liking
6. Optionally rename `music.htm` to `index.html`

## Proposed nginx configuration
The following configuration will _not_ ask for a password when you share a song/folder, assuming that the folder `library` is used for the music root (as set in `music.php` via `$root = 'library';`).
You'll need to create an [Apache htpasswd](http://www.htaccesstools.com/htpasswd-generator/) file (e.g. `/srv/http/.music.pwd`).
```
http {

	server {
		listen 80;
		server_name music.mydomain.com;
		return 301 https://$server_name$request_uri;	# enforce https
	}

	server {
		listen 443 ssl;
		server_name music.mydomain.com;

		ssl_certificate /etc/letsencrypt/live/music.mydomain.com/fullchain.pem;
		ssl_certificate_key /etc/letsencrypt/live/music.mydomain.com/privkey.pem;

		location /.well-known/acme-challenge {	# If you use Let's Encrypt
			root /var/lib/letsencrypt;
			default_type "text/plain";
			try_files $uri =404;
		}

		location / {
			root /srv/http/music;
			fastcgi_param PHP_VALUE open_basedir="/srv/http/music/";
			index music.htm;
			expires 14d;

			location = /music.htm {
				set $auth "Wanna play some music?";
				if ($arg_play ~ library\/(?!\/|\.).+\/(?!\/|\.).+) {
					set $auth off;	# Don't ask for password when opening shared link
				}
				auth_basic $auth;
				auth_basic_user_file /srv/http/.music.pwd;
			}

			location ~ \.php$ {
				access_log off;
				include fastcgi_params;
				fastcgi_split_path_info ^(.+\.php)(/.+)$;
				fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
				fastcgi_param PATH_INFO $fastcgi_path_info;
				fastcgi_param HTTPS on;
				fastcgi_param modHeadersAvailable true; #Avoid sending the security headers twice
				fastcgi_pass unix:/run/php-fpm/php-fpm.sock;
				try_files $uri =404;
				fastcgi_read_timeout 180;
			}
		}

		location ~* favicon.ico {
			access_log off;
			error_log off;
		}

		location ~* robots.txt {
			return 200 "User-agent: *\nDisallow: /";
		}
	}

}
```