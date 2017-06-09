Ved import av komplett NVDB-pakke kommer feilmeldingen File Sharing lock count exceeded (Error 3052)

Løsningen er å endre nøkkelen MaxLocksPerFile under aktuell Jet-versjon i Registry. Den står som default 9500, kan for eksempel settes til 300000.

Se også http://blogs.itsynergy.co/aorozcoz/2012/10/26/file-sharing-lock-count-exceeded-error-3052-enterprise-architect-error-synchronizing-replicas/