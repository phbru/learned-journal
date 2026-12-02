#Azure #ServiceBus
- **`Complete`** : le message a été traité avec succès et est **supprimé définitivement** de la queue/subscription.
- **`Abandon`** : le traitement a échoué ou doit être recommencé. Le message est **remis disponible immédiatement** pour être retraité et son **DeliveryCount est incrémenté**