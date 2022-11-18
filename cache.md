# Rafraichir le cache

Avec l'utilisation du Azure CDN, l'aide en ligne est mise en cache et lors des futurs déploiements, elle ne sera pas automatiquement accessible par les clients : une manipulation supplémentaire est nécessaire pour afficher les mises à jour apportées à l'aide en ligne. Pour cela :

* dans Azure, accéder au CDN de l'aide en ligne. Il se trouve à [cette adresse](https://portal.azure.com/#@isogeo.fr/resource/subscriptions/82885610-5841-4749-8d71-46f56b643ad2/resourceGroups/isogeo/providers/microsoft.cdn/profiles/isogeo-help/overview), dans le groupe de ressource _isogeo_,
* dans la vue d'ensemble, cliquer sur le bouton _Vider_,
* sélectionner le point de terminaison _prodisogeohelp.azureedge.net_, et cocher _Vider tout_, puis valider.
* attendre quelques secondes, puis accéder à vos changements dans l'aide en ligne. Il se peut que les modifications ne soient pas tout de suite visibles, et que vous ayez besoin de vider également le cache de votre navigateur.

![Rafraichir le cache](azure_cdn_cache.png)
