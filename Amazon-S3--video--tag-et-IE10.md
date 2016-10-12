Les vidéos tags dans IE10 ne jouent pas si le serveur ne sert pas le bon Content-Type. Pour un `.mp4` on doit donc setter le Content-Type à `video/mp4`.

Dans Amazon S3, ce Content-Type n'existe pas et il faut l'entrer à la main. Sélectionnez le texte d'une autre option et tapez à la main `video/mp4`.