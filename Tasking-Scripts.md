
`GO`
`/****** Object:  Table [dbo].[TaskActions]    Script Date: 13/10/2016 14:03:21 ******/`
`SET ANSI_NULLS ON`
`GO`
`SET QUOTED_IDENTIFIER ON`
`GO`
`CREATE TABLE [dbo].[TaskActions](`
	`[TaskActionId] [uniqueidentifier] NOT NULL,`
	`[TaskTypeId] [uniqueidentifier] NULL,`
	`[TaskAction] [nvarchar](50) NULL,`
	`[TaskValue] [int] NULL,`
 `CONSTRAINT [PK_TaskActions] PRIMARY KEY CLUSTERED `
`(`
	`[TaskActionId] ASC`
`)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]`
`) ON [PRIMARY]`

GO
/****** Object:  Table [dbo].[TaskLibrary]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[TaskLibrary](
	[TaskTypeId] [uniqueidentifier] NOT NULL,
	[TaskName] [nvarchar](50) NULL,
	[FormId] [uniqueidentifier] NULL,
	[TaskDescription] [nvarchar](max) NULL,
	[EmailNotification] [bit] NULL,
	[Escalation] [bit] NULL,
	[EscalationTimeId] [uniqueidentifier] NULL,
	[EmailTemplateId] [uniqueidentifier] NULL,
	[Slots] [int] NULL,
 CONSTRAINT [PK_TaskLibrary] PRIMARY KEY CLUSTERED 
(
	[TaskTypeId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO
/****** Object:  Table [dbo].[Tasks]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[Tasks](
	[TaskId] [uniqueidentifier] NOT NULL,
	[WorkflowType] [uniqueidentifier] NULL,
	[SN] [nvarchar](50) NULL,
	[Username] [nvarchar](50) NULL,
	[BusinesObjectId] [nvarchar](50) NULL,
	[ProcessInstanceId] [int] NULL,
	[TaskTypeId] [uniqueidentifier] NULL,
	[TaskAction] [nvarchar](50) NULL,
	[DestinationKey] [uniqueidentifier] NULL,
 CONSTRAINT [PK_Tasks_1] PRIMARY KEY CLUSTERED 
(
	[TaskId] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY]

GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActions]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
create  procedure [dbo].[sp_TaskActions]
@TaskTypeId uniqueidentifier 


as

select TaskAction,TaskValue  from TaskActions where TaskTypeId = @TaskTypeId

GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActionsCreate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
create PROC [dbo].[sp_TaskActionsCreate]


	@TaskTypeId uniqueidentifier,
	@TaskAction nvarchar(50),
	@TaskValue int
AS

	Declare @TaskActionId uniqueidentifier
	Set 	@TaskActionId = NEWID()

	INSERT INTO TaskActions (
		[TaskActionId],
		[TaskTypeId],
		[TaskAction],
		[TaskValue]
	)
	VALUES (
		@TaskActionId,
		@TaskTypeId,
		@TaskAction,
		@TaskValue
	)
	SELECT @TaskActionId as 'TaskActionId'



GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActionsDelete]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskActionsDelete]
	@TaskActionId uniqueidentifier
AS
SET NOCOUNT ON

DELETE FROM TaskActions
WHERE [TaskActionId] = @TaskActionId

SET NOCOUNT OFF



GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActionsList]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskActionsList]
AS
SET NOCOUNT ON

SELECT [TaskActionId], 
	[TaskTypeId], 
	[TaskAction], 
	[TaskValue]
FROM TaskActions


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActionsRead]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskActionsRead]
	@TaskTypeId uniqueidentifier,
	@TaskValue int
AS
SET NOCOUNT ON

SELECT [TaskActionId], 
	[TaskTypeId], 
	[TaskAction], 
	[TaskValue]
FROM TaskActions
WHERE [TaskTypeId] = @TaskTypeId
and [TaskValue] = @TaskValue


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TaskActionsUpdate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
create PROC [dbo].[sp_TaskActionsUpdate]

	@TaskActionId uniqueidentifier,
	@TaskTypeId uniqueidentifier,
	@TaskAction nvarchar(50),
	@TaskValue int
AS

	UPDATE TaskActions SET 
		[TaskTypeId] = @TaskTypeId,
		[TaskAction] = @TaskAction,
		[TaskValue] = @TaskValue
	WHERE [TaskActionId] = @TaskActionId





GO
/****** Object:  StoredProcedure [dbo].[sp_TaskLibraryCreate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskLibraryCreate]


	@TaskName nvarchar(50),
	@FormId uniqueidentifier,
	@TaskDescription nvarchar(max),
	@EmailNotification bit,
	@Escalation bit,
	@EscalationTimeId uniqueidentifier,
	@EmailTemplateId uniqueidentifier,
	@Slots int
AS

Declare 	@TaskTypeId uniqueidentifier
Set 	@TaskTypeId = newid()


	INSERT INTO TaskLibrary (
		[TaskTypeId],
		[TaskName],
		[FormId],
		[TaskDescription],
		[EmailNotification],
		[Escalation],
		EscalationTimeId,
		EmailTemplateId,
		Slots
	)
	VALUES (
		@TaskTypeId,
		@TaskName,
		@FormId,
		@TaskDescription,
		@EmailNotification,
		@Escalation,
		@EscalationTimeId,
		@EmailTemplateId,
		@Slots
	)
	SELECT @TaskTypeId As 'TaskTypeId'


GO
/****** Object:  StoredProcedure [dbo].[sp_TaskLibraryDelete]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskLibraryDelete]
	@TaskTypeId uniqueidentifier
AS
SET NOCOUNT ON

DELETE FROM TaskLibrary
WHERE [TaskTypeId] = @TaskTypeId

SET NOCOUNT OFF



GO
/****** Object:  StoredProcedure [dbo].[sp_TaskLibraryList]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskLibraryList]
AS
SET NOCOUNT ON

SELECT [TaskTypeId], 
	[TaskName], 
	[FormId], 
	[TaskDescription], 
	[EmailNotification],
	[Escalation],
		EscalationTimeId,
		EmailTemplateId,
		Slots
FROM TaskLibrary


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TaskLibraryRead]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskLibraryRead]
	@TaskTypeId uniqueidentifier
AS
SET NOCOUNT ON

SELECT [TaskTypeId], 
	[TaskName], 
	[FormId], 
	[TaskDescription], 
	[EmailNotification],
	[Escalation],
		EscalationTimeId,
		EmailTemplateId,
		Slots
FROM TaskLibrary
WHERE [TaskTypeId] = @TaskTypeId


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TaskLibraryUpdate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TaskLibraryUpdate]

	@TaskTypeId uniqueidentifier,
	@TaskName nvarchar(50),
	@FormId uniqueidentifier,
	@TaskDescription nvarchar(max),
	@EmailNotification bit,
	@Escalation bit,
	@EscalationTimeId uniqueidentifier,
	@EmailTemplateId uniqueidentifier,
	@Slots int
AS

	UPDATE TaskLibrary SET 
		[TaskName] = @TaskName,
		[FormId] = @FormId,
		[TaskDescription] = @TaskDescription,
		[EmailNotification] = @EmailNotification,
		Escalation = @Escalation,
		EscalationTimeId = @EscalationTimeId,
		EmailTemplateId = @EmailTemplateId,
		Slots = @Slots
	WHERE [TaskTypeId] = @TaskTypeId



GO
/****** Object:  StoredProcedure [dbo].[sp_TaskRegisterDestination]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
create PROC [dbo].[sp_TaskRegisterDestination]

	@WorkflowType uniqueidentifier,
	@SN nvarchar(50),
	@Username nvarchar(50),
	@BusinesObjectId nvarchar(50),
	@ProcessInstanceId int,
	@TaskTypeId uniqueidentifier,
	@TaskAction nvarchar(50),
	@DestinationKey uniqueidentifier
AS

Declare @TaskId uniqueidentifier
Set @TaskId = NEWID()
	
	INSERT INTO Tasks (
		[TaskId],
		[WorkflowType],
		[Username],
		[BusinesObjectId],
		[ProcessInstanceId],
		[TaskTypeId],
		DestinationKey
	)
	VALUES (
		@TaskId,
		@WorkflowType,
		
		@Username,
		@BusinesObjectId,
		@ProcessInstanceId,
		@TaskTypeId,
	
		@DestinationKey
	)

	SELECT @TaskId As 'TaskId'




GO
/****** Object:  StoredProcedure [dbo].[sp_TaskResult]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE  procedure [dbo].[sp_TaskResult]

@DestinationKey uniqueidentifier 


as

select COUNT(TasKID) as 'total' ,TaskAction  FROM Tasks
Where DestinationKey = @DestinationKey
GROUP BY TaskAction


GO
/****** Object:  StoredProcedure [dbo].[sp_TasksCreate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TasksCreate]

	@WorkflowType uniqueidentifier,
	@Username nvarchar(50),
	@BusinesObjectId nvarchar(50),
	@ProcessInstanceId int,
	@TaskTypeId uniqueidentifier,
	@DestinationKey uniqueidentifier
AS

Declare @TaskId uniqueidentifier
Set @TaskId = NEWID()
	
	INSERT INTO Tasks (
		[TaskId],
		[WorkflowType],
		[Username],
		[BusinesObjectId],
		[ProcessInstanceId],
		[TaskTypeId],
		DestinationKey
	)
	VALUES (
		@TaskId,
		@WorkflowType,
		
		@Username,
		@BusinesObjectId,
		@ProcessInstanceId,
		@TaskTypeId,
	
		@DestinationKey
	)

	SELECT @TaskId As 'TaskId'




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksCreateUpdate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TasksCreateUpdate]

	@TaskId uniqueidentifier,
	@WorkflowType uniqueidentifier,
	@SN nvarchar(50),
	@Username nvarchar(50),
	@BusinesObjectId nvarchar(50),
	@ProcessInstanceId int,
	@TaskTypeId uniqueidentifier,
	@TaskAction nvarchar(50)
AS
SET NOCOUNT ON
IF @TaskId = '' BEGIN
	INSERT INTO Tasks (
		[TaskId],
		[WorkflowType],
		[SN],
		[Username],
		[BusinesObjectId],
		[ProcessInstanceId],
		[TaskTypeId],
		[TaskAction]
	)
	VALUES (
		@TaskId,
		@WorkflowType,
		@SN,
		@Username,
		@BusinesObjectId,
		@ProcessInstanceId,
		@TaskTypeId,
		@TaskAction
	)
	SELECT SCOPE_IDENTITY() As InsertedID
END
ELSE BEGIN
	UPDATE Tasks SET 
		[WorkflowType] = @WorkflowType,
		[SN] = @SN,
		[Username] = @Username,
		[BusinesObjectId] = @BusinesObjectId,
		[ProcessInstanceId] = @ProcessInstanceId,
		[TaskTypeId] = @TaskTypeId,
		[TaskAction] = @TaskAction
	WHERE [TaskId] = @TaskId

END

SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksDelete]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TasksDelete]
	@TaskId uniqueidentifier
AS
SET NOCOUNT ON

DELETE FROM Tasks
WHERE [TaskId] = @TaskId

SET NOCOUNT OFF



GO
/****** Object:  StoredProcedure [dbo].[sp_TasksList]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TasksList]
AS
SET NOCOUNT ON

SELECT [TaskId], 
	[WorkflowType], 
	[SN], 
	[Username], 
	[BusinesObjectId], 
	[ProcessInstanceId], 
	[TaskTypeId], 
	[TaskAction],
	DestinationKey
FROM Tasks


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksListbyDestinationKey]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
Create PROC [dbo].[sp_TasksListbyDestinationKey]

@DestinationKey uniqueidentifier
AS
SET NOCOUNT ON

SELECT [TaskId], 
	[WorkflowType], 
	[SN], 
	[Username], 
	[BusinesObjectId], 
	[ProcessInstanceId], 
	[TaskTypeId], 
	[TaskAction],
	DestinationKey
FROM Tasks
where DestinationKey = @DestinationKey

SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksRead]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROC [dbo].[sp_TasksRead]
	@TaskId uniqueidentifier
AS
SET NOCOUNT ON

SELECT [TaskId], 
	[WorkflowType], 
	[SN], 
	[Username], 
	[BusinesObjectId], 
	[ProcessInstanceId], 
	[TaskTypeId], 
	[TaskAction],
	DestinationKey
FROM Tasks
WHERE [TaskId] = @TaskId


SET NOCOUNT OFF




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksUpdate]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
create PROC [dbo].[sp_TasksUpdate]

	@TaskId uniqueidentifier,
	@WorkflowType uniqueidentifier,
	@SN nvarchar(50),
	@Username nvarchar(50),
	@BusinesObjectId nvarchar(50),
	@ProcessInstanceId int,
	@TaskTypeId uniqueidentifier,
	@TaskAction nvarchar(50)
AS

	UPDATE Tasks SET 
		[WorkflowType] = @WorkflowType,
		[SN] = @SN,
		[Username] = @Username,
		[BusinesObjectId] = @BusinesObjectId,
		[ProcessInstanceId] = @ProcessInstanceId,
		[TaskTypeId] = @TaskTypeId,
		[TaskAction] = @TaskAction
	WHERE [TaskId] = @TaskId




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksUpDateAction]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
Create  procedure [dbo].[sp_TasksUpDateAction]

@TaskAction nvarchar(50),
@TaskId UniqueIdentifier


as

Update Tasks Set TaskAction = @TaskAction
Where TaskId = @TaskId




GO
/****** Object:  StoredProcedure [dbo].[sp_TasksUpDateSN]    Script Date: 13/10/2016 14:03:21 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
Create  procedure [dbo].[sp_TasksUpDateSN]

@SN nvarchar(50),
@TaskId UniqueIdentifier


as

Update Tasks Set SN = @SN
Where TaskId = @TaskId




GO
