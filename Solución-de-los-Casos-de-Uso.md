### Crear Administrator
   El administrador del sitio ingresa Name, LastName y MailAddresss por medio de una instancia de la clase Page.
   Con la información del formulario de la clase Page se crea  el objeto Administrator.
   DBContext persiste el objeto Administrator.

### Crear Roles
   El administrador del sitio ingresa Level y Descripción por medio de un formulario de un objeto Page.
   Con la información del formulario de la clase Page se crea  el objeto Role.
   DBContext persiste el objeto Role.

### Crear, dar de baja y alta Client:

  El cliente ingresa Name, LastName y MailAddresss en un formulario de la clase Page.
  Con la información del formulario de la clase Page se crea  el objeto Client.
  DBContext persiste el objeto Client.
  El administrador ve por medio de un objeto Page la lista de Client por aprobar.
  El administrador, por medio de Page y el objeto Administrator, activa el objeto Client.
  El administrador también puede desactivar Client de la misma manera.
  DBContext persiste este cambio.
  
###  Crear, dar de baja y alta Technician:
 
  El estudiante-tecnico ingresa Name, LastName, MailAddresss y lista de Roles en un formulario de la clase Page.
  Se crea objecto Technician, que en su constructor lleva Name, LastName, MailAddresss y Roles.
  DBContext persiste el objeto Technician.
  El administrador ve por medio de un objeto Page la lista de Technician por aprobar.	
  El objecto Administrator le envia un mensaje al objeto Technician, activándolo.
  Administrator también puede desactivar Technician por medio de un mensaje.
  DBContext persiste este cambio.
  
### Crear, dar de baja y alta Project:

  El cliente llena un formulario por medio de la clase Page con la información para crear un objeto Project
  El objeto Client asociado al cliente utiliza el método CreateProject que crea un objeto Project con la información del 
  formulario en Page.
  El objeto Project en su constructor lleva: HourLoad, Client, Roles requeridos.
  El administrador ve por medio de un objeto Page la lista de Project por aprobar.
  El objeto Administrator asociado al administrador envia un mensaje a Project, cambiando el atributo ApprovedStatus.
  DBContext persiste este cambio.
  
###  Vincular Proyecto a Técnicos:
 
  El administrador ve por medio de un objeto Page la lista de Project sin Technician, y lista Technician disponibles.
  El objeto Administrator asociado al administrador envia un mensaje a Project, con un Objeto Technician, agregando éste 
  último a la lista Technicians en Project.
  DBContext persiste este cambio.

### Terminar Project:

  El cliente ve una lista de proyectos no terminados en Page.
  Por medio del objeto Client asociado envia un mensaje al objeto Project para cambiar el atributo CompletionStatus a 
  true.
  DBContext persiste este cambio.
 
### Crear Feedback:

  El cliente ve en Page una lista de Project sin objeto Feedback.
  Por medio de un formulario llena la información necesaria para crear el objeto Feedback
  Con esta información se crea un objeto Feedback y se lo asigna a Project.
  DBContext persiste este cambio.

### Calcular Compensation:

  Al cambiar el atributo CompletionStatus de Project a true, se envia un objeto al objeto Compensation para calcular el 
  total a pagar al estudiante-técnico.
  El objeto Compensation utiliza atributos en Project para calcular y devolver TotalCompensation.
  El cliente puede ver por medio de Page las compensaciones asociadas a la lista de Project de su objeto Client.
  DBContext persiste este cambio.

### Crear lista ordenada de tecnicos de acuerdo a distintos criterios:
  
  El objeto Ranking pide a DBContext la lista de Technicians y Projects. 
  En base a ésta lista de Projects, Technicians, Feedback y un criterio a definir se devuelve una lista ordena de 
  Technician.
  Esta lista ordenada se puede ver por medio de Page.

### Modificar Roles en Technician:

  El administrador del sistema vé la lista de objetos Technician por medio de Page.
  Por medio de un formulario en Page envia mensajes a un objeto Client para quitar, modificar o agregar un Role en Client.
  DBContext persiste este cambio.