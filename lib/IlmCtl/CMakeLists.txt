include_directories( "${CMAKE_CURRENT_SOURCE_DIR}" )

add_library( IlmCtl STATIC
 CtlAddr.cpp
 CtlAlign.cpp
 CtlExc.cpp
 CtlFunctionCall.cpp
 CtlInterpreter.cpp
 CtlLContext.cpp
 CtlLex.cpp
 CtlMessage.cpp
 CtlModule.cpp
 CtlModuleSet.cpp
 CtlParser.cpp
 CtlRcPtr.cpp
 CtlSymbolTable.cpp
 CtlSyntaxTree.cpp
 CtlTokens.cpp
 CtlType.cpp
 CtlTypeStorage.cpp
 CtlStdType.cpp
)

target_link_libraries( IlmCtl IlmBase::Imath IlmBase::Iex IlmBase::IlmThread IlmBase::Half )

set_target_properties( IlmCtl PROPERTIES
  NO_SYSTEM_FROM_IMPORTED TRUE
  VERSION ${CTL_VERSION}
  SOVERSION ${CTL_VERSION}
)

#install( FILES
#	CtlAddr.h
#	CtlAlign.h
#	CtlErrors.h
#	CtlExc.h
#	CtlFunctionCall.h
#	CtlInterpreter.h
#	CtlLContext.h
#	CtlMessage.h
#	CtlModule.h
#	CtlRcPtr.h
#	CtlReadWriteAccess.h
#	CtlSymbolTable.h
#	CtlSyntaxTree.h
#	CtlTokens.h
#	CtlType.h
#	CtlTypeStorage.h
#	CtlStdType.h
#	CtlVersion.h
# DESTINATION include/CTL )
#
#install( TARGETS IlmCtl DESTINATION lib )
