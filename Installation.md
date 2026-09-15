## Using Docker
Use `docker-compose.yml` from the [`docker` branch](/ltguillaume/music-folder-player/src/branch/docker). Further instructions can be found there. Please provide feedback in [this issue](/ltguillaume/music-folder-player/issues/52).

## Requirements
- PHP (tested on PHP v5.6, 7 and 8)

## Preparation
- In order to properly detect artist names, you can specify the default folder structure for your songs in `music.ini` (check `pathexp` in `music.defaults.ini`). The preferred folder structure is `Artist - (Year) Album/Track - Title.ext`  
(i.e. filename should contain track title, direct parent folder should contain artist and album title, separator should be `-`)  
- Tip: on a computer used for a party, get [OpenKiosk](http://openkiosk.mozdevgroup.com) and disable `Set inactive terminal` for a kiosk feeling and some additional security for the lock mode

## Quick test setup (2 mins)
_To be able to download folders as zip files, there's one requirement. In Windows, you'll need to put the location of [7-Zip](https://7-zip.org/download.html)'s `7z.exe` in the Windows path environment variable. In Linux, you'll have to install the `zip` package on your server._
#### Laragon
1. Download and run [Laragon](https://laragon.org/download/) (Portable)
2. Put the `music*.*` files into the folder `laragon/www`
3. Create a folder `library` in `laragon/htdocs(/subfolder)` with some music files, or a symlink called `library` to some folder with music files ([instructions for Windows](/ltguillaume/music-folder-player/issues/18#issuecomment-860107))
4. Navigate to `localhost(/subfolder)/music.htm` in your browser 
#### XAMPP
1. Download and run [xampp](https://www.apachefriends.org) (Portable)
2. Put the `music*.*` files into the folder `xampp/htdocs` or a subfolder
3. Create a folder `library` in `xampp/htdocs(/subfolder)` with some music files, or a symlink called `library` to some folder with music files ([instructions for Windows](/ltguillaume/music-folder-player/issues/18#issuecomment-860107))
4. Navigate to `localhost(/subfolder)/music.htm` in your browser 

## Installation on a server
_To be able to download folders as zip files, there's one requirement. In Windows, you'll need to put the location of [7-Zip](https://7-zip.org/download.html)'s `7z.exe` in the Windows path environment variable. In Linux, you'll have to install the `zip` package on your server._
1. Put `music*.*` into a folder on your web server
2. For online playlists or a cached library, make sure the user (e.g. `http`) used by PHP has write permissions for the folder `music.pls` (or disable online playlists and cache (as is default) in `music.js`)
3. __v3+__: If you want to change some of the default settings, either copy `music.defaults.ini` to `music.ini` and change the values, or set only the variables you'd like to change (recommended, but don't forget including the lines [server] and [client] and to correctly position the variables underneath them). You'll need to do this either way if you don't use the default folder `library` for the music files: the variable `root` (under `[server]` needs to correspond with your music folder, relative to the folder with `music*.*`.  
__[v2](/ltguillaume/music-folder-player/src/branch/2.5.6)__: Edit `music.php` so that the variable `$root` corresponds with your music folder, relative to the folder with `music*.*`  
_Or you could create a symbolic link called `library` to a folder elsewhere ([instructions for Windows](/ltguillaume/music-folder-player/issues/18#issuecomment-860107))_.
4. __v3+__: Edit the variables in `music.ini` (copied from `music.ini.template`) to your liking  
__[v2](/ltguillaume/music-folder-player/src/branch/2.5.6)__: Edit the variables at the top of `music.js` to your liking
5. Optionally rename `music.htm` to `index.html`

## Proposed nginx configuration
The following configuration will _not_ ask for a password when you share a song/folder.  
You'll need to create an [Apache htpasswd](http://www.htaccesstools.com/htpasswd-generator/) file (e.g. `/srv/http/.music.pwd`).
```
http {

	server {
		listen 80;
		server_name music.mydomain.com;
		return 301 https://$server_name$request_uri;	# enforce https
	}

	server {
		listen 443 ssl http2;
		server_name music.mydomain.com;

		ssl_certificate /etc/letsencrypt/live/music.mydomain.com/fullchain.pem;
		ssl_certificate_key /etc/letsencrypt/live/music.mydomain.com/privkey.pem;

		root /srv/http/music;

		# If you use Let's Encrypt
		location /.well-known/acme-challenge {
			root /var/lib/letsencrypt;
			default_type "text/plain";
			try_files $uri =404;
		}

		location / {
			fastcgi_param PHP_VALUE open_basedir="/srv/http/music/";
			try_files $uri $uri/ =404;
			index music.htm;
			expires 30d;

			auth_basic_user_file /srv/http/.music.pwd;

			add_header Strict-Transport-Security "max-age=15768000; includeSubDomains";
			add_header X-Content-Type-Options nosniff;
			add_header X-Frame-Options "SAMEORIGIN";
			add_header X-XSS-Protection "1; mode=block";
			add_header X-Robots-Tag none;
			add_header Referrer-Policy "no-referrer" always;

			location ~ /music.*\.(?:css|htm|js|php|svg)$ {
				# Prevent caching
				etag off;
				expires -1;

				location ~ /music\.htm$ {
					set $auth "Wanna play some music?";
					if ($arg_play ~ ^(c:.+|pl:.+)) {
						set $auth off;
					}
					auth_basic $auth;
				}

				location ~ /music\.php$ {
					access_log off;

					set $auth "Wanna play some music?";
					if ($args ~ ^(dl$|pl$|play=)) {
						set $auth off;
					}
					auth_basic $auth;

					fastcgi_read_timeout 180;
					fastcgi_pass php-fpm;	# Needs socket php-fpm to be set up
					fastcgi_split_path_info ^(.+?\.php)(\/.*|)$;
					try_files $fastcgi_script_name =404;
					include fastcgi_params;
					fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
					fastcgi_param PATH_INFO $fastcgi_path_info;
					fastcgi_param HTTPS on;
					fastcgi_param modHeadersAvailable true;	#Avoid sending the security headers twice
				}
			}

			# Prevent serving configuration file
			location /music.ini {
				return 404;
			}
		}

		location ~* favicon.ico {
			access_log off;
			error_log /dev/null;
		}

		location ~* robots.txt {
			return 200 "User-agent: *\nDisallow: /";
		}
	}

}
```